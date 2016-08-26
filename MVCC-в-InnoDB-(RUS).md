### Устройство

Таблицы InnoDB представлены в виде b-tree под названием _clustered index_. В ходе работы транзакций, все изменения попадают в это дерево сразу. Когда транзакция изменяет существующую запись, она добавляет "откат": предыдущее значение записи в _undo log_. Таким образом, для получения консистентных значений записей используется их ретроспектива.

У каждой записи есть _rollback pointer_ указывающий на её предыдущее значение и _transaction id_ -- номер транзакции создавшей текущее значение. Чтобы выполнить SELECT в данный момент времени, нужно запомнить все номера активных транзакций и текущее значение счётчика транзакций. Таким образом, для получения нужного момента времени откатываются все транзакции из будущего (_transaction id_ больше сохранённого счётчика), а также все незавершённые на момент времени транзакции (список которых мы получили в тот момент времени). В транзакциях REPEATABLE READ и READ COMMITTED этот принцип используется одинаково, за тем лишь исключением, что момент времени выбирается по-разному. Для REPEATABLE READ момент времени фиксируется при первом SELECT (либо в начале транзакции, если используется кляуза START TRANSACTION WITH CONSISTENT SNAPSHOT), для READ COMMITTED для каждого нового SELECT берётся новый момент времени. В транзакциях READ UNCOMMITTED дерево используется "как есть" -- откаты не производятся.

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

Существующие техники выбора момента времени и поиска нужной ретроспективы имеют недостатки производительности. Кроме того, повторные изменения записи в рамках одной транзакции порождают избыточные undo записи. Теперь об этом по-порядку...

#### Недостатки выбора момента времени

Каждая запись таблицы (как в настоящем виде в дереве clustered index, так и в ретроспективе в undo logs) промаркирована некоторым моментом времени "transaction id" (`DB_TRX_ID`). Этот момент времени соответствует началу транзакции под номером DB_TRX_ID. Но так, как мы ищем точки соответствующие *окончанию* транзакции, а не *началу* транзакции, то такая маркировка по DB_TRX_ID требует дополнительной обработки (см. `read_view_sees_trx_id` выше).

Было бы куда лучше, если бы записи имели маркировку окончаний транзакций. Т.е. по окончании текущей транзакции мы имеем некоторое логическое время, равное количеству завершённых транзакций. И это время мы ассоциируем с номером текущей транзакции. В таком случае, не нужно будет копировать список активных транзакций (коих могут быть тысячи), а затем осуществлять поиск вхождения DB_TRX_ID в этот список. Вместо этого, нужно будет получить логическое время окончания транзакции под номером DB_TRX_ID и просто сравнить это время с искомым моментом.

#### Недостатки поиска ретроспективы

#### Избыточные undo записи

#### Transaction system

Глобальный объект. Содержит списки активных RO и RW транзакций. Список RW транзакций используется для отката в текущую точку времени.