## Принцип работы мультиверсионного механизма

Таблицы InnoDB представлены в виде b-tree под названием _clustered index_. В ходе работы транзакций, все изменения попадают в это дерево сразу. Когда транзакция изменяет существующую запись, она добавляет "откат": предыдущее значение записи в _undo log_. Таким образом, для получения консистентных значений записей используется их _ретроспектива_.

У каждой записи есть _rollback pointer_ указывающий на её предыдущее значение и _transaction id_ -- номер транзакции создавшей текущее значение. Чтобы выполнить SELECT в данный момент времени, нужно запомнить все номера активных транзакций и текущее значение счётчика транзакций. Таким образом, для получения нужного момента времени откатываются все транзакции из будущего (_transaction id_ больше сохранённого счётчика), а также все незавершённые на искомый момент времени транзакции (список которых мы получили в тот момент времени). В транзакциях REPEATABLE READ и READ COMMITTED этот принцип используется одинаково, за тем лишь исключением, что момент времени выбирается по-разному. Для REPEATABLE READ момент времени фиксируется при первом SELECT (либо в начале транзакции, если используется кляуза START TRANSACTION WITH CONSISTENT SNAPSHOT), для READ COMMITTED для каждого нового SELECT берётся новый момент времени. В транзакциях READ UNCOMMITTED дерево используется "как есть" -- откаты не производятся.

```
   4613                 /* This is a non-locking consistent read: if necessary, fetch
   4614                 a previous version of the record */
   4615
   4616                 if (trx->isolation_level == TRX_ISO_READ_UNCOMMITTED) {
   4617
   4618                         /* Do nothing: we let a non-locking SELECT read the
   4619                         latest version of the record */
   4620
   4621                 } else if (index == clust_index) {
   4622
   4623                         /* Fetch a previous version of the row if the current
   4624                         one is not visible in the snapshot; if we have a very
   4625                         high force recovery level set, we try to avoid crashes
   4626                         by skipping this lookup */
   4627
   4628                         if (UNIV_LIKELY(srv_force_recovery < 5)
   4629                             && !lock_clust_rec_cons_read_sees(
   4630                                     rec, index, offsets, trx->read_view)) {
   4631
   4632                                 rec_t*  old_vers;
   4633                                 /* The following call returns 'offsets'
   4634                                 associated with 'old_vers' */
   4635                                 err = row_sel_build_prev_vers_for_mysql(
   4636                                         trx->read_view, clust_index,
   4637                                         prebuilt, rec, &offsets, &heap,
   4638                                         &old_vers, &mtr);
   4639
   ....                                 ...
   4651
   4652                                 rec = old_vers;
   4653                         }
   4654                 } else {
```

А здесь содержится принцип выбора момента времени описанный выше (вызывается из `lock_clust_rec_cons_read_sees`):

```
     84 UNIV_INLINE
     85 bool
     86 read_view_sees_trx_id(
     87 /*==================*/
     88         const read_view_t*      view,   /*!< in: read view */
     89         trx_id_t                trx_id) /*!< in: trx id */
     90 {
     91         if (trx_id < view->up_limit_id) {
     92
     93                 return(true);
     94         } else if (trx_id >= view->low_limit_id) {
     95
     96                 return(false);
     97         }
     98
     99         /* Do a binary search over this view's descriptors array */
    100
    101         return(trx_find_descriptor(view->descriptors, view->n_descr,
    102                                    trx_id) == NULL);
    103 }
```

### Соображения на тему производительности

Существующие техники выбора момента времени и поиска нужной версии записи имеют недостатки производительности в некоторых специфических случаях. Кроме того, повторные изменения записи в рамках одной транзакции порождают избыточные undo записи. Теперь об этом по-порядку...

#### Недостатки выбора момента времени

Каждая запись таблицы (как в настоящем виде в дереве clustered index, так и в ретроспективе в undo logs) промаркирована некоторым моментом времени "transaction id" (`DB_TRX_ID`). Этот момент времени соответствует началу транзакции под номером DB_TRX_ID. Но так, как мы ищем точки соответствующие *окончанию* транзакции, а не *началу* транзакции, то такая маркировка по DB_TRX_ID требует дополнительной обработки (см. `read_view_sees_trx_id` выше).

Было бы куда лучше, если бы записи имели маркировку окончаний транзакций. Т.е. по окончании текущей транзакции мы имеем некоторое логическое время, равное количеству завершённых транзакций. И это время мы ассоциируем с номером текущей транзакции. В таком случае, не нужно будет копировать список активных транзакций (коих могут быть тысячи), а затем осуществлять поиск вхождения DB_TRX_ID в этот список. Вместо этого, нужно будет достать логическое время окончания транзакции под номером DB_TRX_ID и просто сравнить это время с искомым моментом. Сохранять такую маркировку в саму запись не представляется возможным, т.к. это время неизвестно на момент обновления записи. Изменять записи ретроспективно также не представляется возможным -- количество записей, изменённых в транзакции может исчисляться миллионами и более. Однако, можно организовать ассоциативный массив по ключу DB_TRX_ID, который будет содержать логическое время окончания транзакции.

#### Недостатки поиска ретроспективы

Для того, чтобы получить искомую версию записи, нужно взять настоящую запись из clustered index, откатить по содержащемуся в ней rollback pointer (`DB_ROLL_PTR`) до предыдущей версии, проверить предыдущую запись на предмет искомости, взять у неё DB_ROLL_PTR, откатить далее, и т.д. Процесс поиска, как минимум, линейный и может значительно замедлить запрос при некотором количестве массивных и повторяющихся изменений. Конечно, случай нетипичный и скорее свидетельствует о неправильном использовании базы, но тем не менее имеются реальные свидетельства подобных случаев.

Как можно сократить линейный поиск? В настоящей реализации с использованием логики `read_view_sees_trx_id` это сделать непросто: можно ускорить поиск до `low_limit_id`, но дальше, как и сейчас, нужно будет проверять каждую версию на попадание в список `view->descriptors`, что в итоге представляется несущественным выигрышем.

Однако, если устранить вышеописанный **недостаток выбора момента времени**, то поиск становится тривиальным и может быть сокращён до логарифмической сложности при помощи соответствующей структуры данных (напр. BST или Skip List).

#### Избыточные undo записи

Если транзакция изменяет одну и ту же запись несколько раз, то каждое такое изменение отражается в undo log. Иметь всю историю изменений записи в рамках одной транзакции не представляется необходимым. Транзакция атомарна -- любая другая ACID-транзакция видит состояние либо до, либо после. T.н. dirty reads (READ UNCOMMITTED) видят текущее состояние независимо от транзакций, но им вообще не нужна никакая история. Если нет других причин, по которым транзакция должна сохранять полную историю своих действий, то изменения в рамках одной записи внутри транзакции можно не добавлять, а перезаписывать. Имеются ли причины для хранения полной истории транзакции -- это тема для дальнейшего исследования.

## Устройство мультиверсионного механизма
#### Transaction system

Глобальный объект (`trx_sys`). Содержит списки активных RO и RW транзакций. Список RW транзакций используется для отката в определённую точку времени.

Также содержит пул rollback сегментов. Из этого пула транзакция получает rollback сегмент (по принципу round-robin):

```
   1047
   1048         if (!trx->read_only) {
   1049                 trx->rseg = trx_assign_rseg_low(
   1050                         srv_undo_logs, srv_undo_tablespaces);
   1051         }
   1052
```

#### Rollback segment

Содержит списки используемых (`insert_undo_list`, `update_undo_list`) или свободных (`insert_undo_cached`, `update_undo_cached`) undo логов.

#### Undo log
При необходимости, транзакция получает каждый из двух видов undo log:

```
   1254         /* If the undo log is not assigned yet, assign one */
   1255
   1256         switch (op_type) {
   1257         case TRX_UNDO_INSERT_OP:
   1258                 undo = trx->insert_undo;
   1259
   1260                 if (undo == NULL) {
   1261
   1262                         err = trx_undo_assign_undo(trx, TRX_UNDO_INSERT);
   1263                         undo = trx->insert_undo;
   1264
   ....                         ...
   1272                 }
   1273                 break;
   1274         default:
   1275                 ut_ad(op_type == TRX_UNDO_MODIFY_OP);
   1276
   1277                 undo = trx->update_undo;
   1278
   1279                 if (undo == NULL) {
   1280                         err = trx_undo_assign_undo(trx, TRX_UNDO_UPDATE);
   1281                         undo = trx->update_undo;
   1282
   ....                         ...
   1288                 }
   1289
   1290                 ut_ad(err == DB_SUCCESS);
   1291         }
```

Undo log либо берётся из пула готовых в rollback segment, либо создаётся новый:
```
   1784         undo = trx_undo_reuse_cached(trx, rseg, type, trx->id, &trx->xid,
   1785                                      &mtr);
   1786         if (undo == NULL) {
   1787                 err = trx_undo_create(trx, rseg, type, trx->id, &trx->xid,
   1788                                       &undo, &mtr);
   1789                 if (err != DB_SUCCESS) {
   1790
   1791                         goto func_exit;
   1792                 }
   1793         }
```

Затем складывается в список активных undo логов в rollback segment:
```
   1795         if (type == TRX_UNDO_INSERT) {
   1796                 UT_LIST_ADD_FIRST(undo_list, rseg->insert_undo_list, undo);
   1797                 ut_ad(trx->insert_undo == NULL);
   1798                 trx->insert_undo = undo;
   1799         } else {
   1800                 UT_LIST_ADD_FIRST(undo_list, rseg->update_undo_list, undo);
   1801                 ut_ad(trx->update_undo == NULL);
   1802                 trx->update_undo = undo;
   1803         }
```

Транзакция экслюзивно владеет своими undo log, в которые последовательно записывает все свои действия:

```
   1306                 switch (op_type) {
   1307                 case TRX_UNDO_INSERT_OP:
   1308                         offset = trx_undo_page_report_insert(
   1309                                 undo_page, trx, index, clust_entry, &mtr);
   1310                         break;
   1311                 default:
   1312                         ut_ad(op_type == TRX_UNDO_MODIFY_OP);
   1313                         offset = trx_undo_page_report_modify(
   1314                                 undo_page, trx, index, rec, offsets, update,
   1315                                 cmpl_info, &mtr);
   1316                 }
```

Затем, после добавления в undo log, синтезируется rollback pointer:

```
     50         roll_ptr = (roll_ptr_t) is_insert << 55
     51                 | (roll_ptr_t) rseg_id << 48
     52                 | (roll_ptr_t) page_no << 16
     53                 | offset;
```

Который попадает в поле DB_ROLL_PTR записи дерева clustered index:
```
   1337         /* Now we can fill in the roll ptr field in entry */
   1338
   1339         if (!(flags & BTR_KEEP_SYS_FLAG)) {
   1340
   1341                 row_upd_index_entry_sys_field(entry, index,
   1342                                               DATA_ROLL_PTR, roll_ptr);
   1343         }
```

По отмене транзакции старые значения записей clustered index будут восстановлены: 

```
    301         if (node->state == UNDO_NODE_INSERT) {
    302
    303                 err = row_undo_ins(node);
    304
    305                 node->state = UNDO_NODE_FETCH_NEXT;
    306         } else {
    307                 ut_ad(node->state == UNDO_NODE_MODIFY);
    308                 err = row_undo_mod(node, thr);
    309         }
``` 
```
   1121
   1122         row_undo_mod_parse_undo_rec(node, dict_locked);
   1123
```
```
    284         /* Try optimistic processing of the record, keeping changes within
    285         the index page */
    286
    287         err = row_undo_mod_clust_low(node, &offsets, &offsets_heap,
    288                                      heap, &rebuilt_old_pk, sys,
    289                                      thr, &mtr, online
    290                                      ? BTR_MODIFY_LEAF | BTR_ALREADY_S_LATCHED
    291                                      : BTR_MODIFY_LEAF);
```

