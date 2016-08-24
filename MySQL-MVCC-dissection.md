##### Problem description: [A little fun with InnoDB multi-versioning](https://blog.jcole.us/2014/04/16/a-little-fun-with-innodb-multi-versioning/)

### Stack analysis
#### INSERT INTO t (a, b) VALUES (#{i}, 0)

Executes once per `#{i}`:
```
#0  trx_undo_page_report_insert (undo_page=0x7f2df6a50000 "", trx=0x7f2dde0f2d78, index=0x7f2dde0c5f78, clust_entry=0x7f2dde0bdff8, mtr=0x7f2e07dd08b0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:245
#1  0x0000000000c1ea56 in trx_undo_report_row_operation (flags=0, op_type=1, thr=0x7f2dde1347a8, index=0x7f2dde0c5f78, clust_entry=0x7f2dde0bdff8, update=0x0, cmpl_info=0, rec=0x0, offsets=0x0, roll_ptr=0x7f2e07dd0e00) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1309
#2  0x0000000000c65ebf in btr_cur_ins_lock_and_undo (flags=0, cursor=0x7f2e07dd0fe0, entry=0x7f2dde0bdff8, thr=0x7f2dde1347a8, mtr=0x7f2e07dd1060, inherit=0x7f2e07dd0e98) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1331
#3  0x0000000000c665ec in btr_cur_optimistic_insert (flags=0, cursor=0x7f2e07dd0fe0, offsets=0x7f2e07dd0f98, heap=0x7f2e07dd0fa8, entry=0x7f2dde0bdff8, rec=0x7f2e07dd0fb0, big_rec=0x7f2e07dd0fa0, n_ext=0, thr=0x7f2dde1347a8, mtr=0x7f2e07dd1060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1555
#4  0x0000000000b8bb26 in row_ins_clust_index_entry_low (flags=0, mode=2, index=0x7f2dde0c5f78, n_uniq=1, entry=0x7f2dde0bdff8, n_ext=0, thr=0x7f2dde1347a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:2558
#5  0x0000000000b8ccbe in row_ins_clust_index_entry (index=0x7f2dde0c5f78, entry=0x7f2dde0bdff8, thr=0x7f2dde1347a8, n_ext=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3001
#6  0x0000000000b8cfce in row_ins_index_entry (index=0x7f2dde0c5f78, entry=0x7f2dde0bdff8, thr=0x7f2dde1347a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3099
#7  0x0000000000b8d292 in row_ins_index_entry_step (node=0x7f2dde134568, thr=0x7f2dde1347a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3176
#8  0x0000000000b8d5b4 in row_ins (node=0x7f2dde134568, thr=0x7f2dde1347a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3316
#9  0x0000000000b8d90e in row_ins_step (thr=0x7f2dde1347a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3441
#10 0x0000000000ba687c in row_insert_for_mysql (mysql_rec=0x7f2dde06a388 "\377\004", prebuilt=0x7f2dde134078) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0mysql.cc:1375
#11 0x0000000000a916bb in ha_innobase::write_row (this=0x7f2dde04a088, record=0x7f2dde06a388 "\377\004") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:8720
#12 0x00000000008d27df in handler::ha_write_row (this=0x7f2dde04a088, buf=0x7f2dde06a388 "\377\004") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:5881
#13 0x000000000065f22b in write_record (thd=0x7f2de738b070, table=0x7f2dde09b870, info=0x7f2e07dd1eb0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:1882
#14 0x000000000065cc6a in mysql_insert (thd=0x7f2de738b070, table_list=0x7f2dde022180, fields=..., values_list=..., update_fields=..., update_values=..., duplic=DUP_ERROR, ignore=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:991
#15 0x0000000000681e7a in mysql_execute_command (thd=0x7f2de738b070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:3894
#16 0x000000000068d168 in mysql_parse (thd=0x7f2de738b070, rawbuf=0x7f2dde022088 "INSERT INTO t (a, b) VALUES (4, 0)", length=34, parser_state=0x7f2e07dd2fa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#17 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7f2de738b070, packet=0x7f2de73b7071 "INSERT INTO t (a, b) VALUES (4, 0)", packet_length=34) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#18 0x000000000067a341 in do_command (thd=0x7f2de738b070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#19 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7f2de7385070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#20 0x00000000007b898c in handle_one_connection (arg=0x7f2de7385070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#21 0x00007f2e0664f6fa in start_thread (arg=0x7f2e07dd4700) at pthread_create.c:333
#22 0x00007f2e05cfcb5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

#### UPDATE t SET b=#{i}

Executes N times per `#{i}`, once per each record (N is size of UPDATE):
```
#0  trx_undo_page_report_modify (undo_page=0x7f2df1814000 "", trx=0x7f2dde0f2d78, index=0x7f2dde0c5f78, rec=0x7f2df09f007d "", offsets=0x7f2e07dd0b30, update=0x7f2dde134bd8, cmpl_info=1, mtr=0x7f2e07dd02e0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:597
#1  0x0000000000c1eac3 in trx_undo_report_row_operation (flags=2, op_type=2, thr=0x7f2dde134d80, index=0x7f2dde0c5f78, clust_entry=0x0, update=0x7f2dde134bd8, cmpl_info=1, rec=0x7f2df09f007d "", offsets=0x7f2e07dd0b30, roll_ptr=0x7f2e07dd08a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1315
#2  0x0000000000c672d9 in btr_cur_upd_lock_and_undo (flags=2, cursor=0x7f2de72fc2f8, offsets=0x7f2e07dd0b30, update=0x7f2dde134bd8, cmpl_info=1, thr=0x7f2dde134d80, mtr=0x7f2e07dd0e50, roll_ptr=0x7f2e07dd08a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1905
#3  0x0000000000c67d55 in btr_cur_update_in_place (flags=2, cursor=0x7f2de72fc2f8, offsets=0x7f2e07dd0b30, update=0x7f2dde134bd8, cmpl_info=1, thr=0x7f2dde134d80, trx_id=6985, mtr=0x7f2e07dd0e50) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:2216
#4  0x0000000000c6840e in btr_cur_optimistic_update (flags=2, cursor=0x7f2de72fc2f8, offsets=0x7f2e07dd0a38, heap=0x7f2e07dd0ae0, update=0x7f2dde134bd8, cmpl_info=1, thr=0x7f2dde134d80, trx_id=6985, mtr=0x7f2e07dd0e50) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:2382
#5  0x0000000000be60e4 in row_upd_clust_rec (node=0x7f2dde134ad0, index=0x7f2dde0c5f78, offsets=0x7f2e07dd0b30, offsets_heap=0x7f2e07dd0ae0, thr=0x7f2dde134d80, mtr=0x7f2e07dd0e50) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0upd.cc:2380
#6  0x0000000000be6dfa in row_upd_clust_step (node=0x7f2dde134ad0, thr=0x7f2dde134d80) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0upd.cc:2756
#7  0x0000000000be706d in row_upd (node=0x7f2dde134ad0, thr=0x7f2dde134d80) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0upd.cc:2846
#8  0x0000000000be74e3 in row_upd_step (thr=0x7f2dde134d80) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0upd.cc:2998
#9  0x0000000000ba756b in row_update_for_mysql (mysql_rec=0x7f2dde06a398 "\377\001", prebuilt=0x7f2dde134078) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0mysql.cc:1812
#10 0x0000000000a92df9 in ha_innobase::update_row (this=0x7f2dde04a088, old_row=0x7f2dde06a398 "\377\001", new_row=0x7f2dde06a388 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:9341
#11 0x00000000008d2afb in handler::ha_update_row (this=0x7f2dde04a088, old_data=0x7f2dde06a398 "\377\001", new_data=0x7f2dde06a388 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:5914
#12 0x000000000076064f in mysql_update (thd=0x7f2de73c7070, table_list=0x7f2dde022158, fields=..., values=..., conds=Reading in symbols for /home/midenok/src/mariadb/mariadb_10.2/sql/item.cc...done.
0x0, order_num=0, order=0x0, limit=18446744073709551615, handle_duplicates=DUP_ERROR, ignore=false, found_return=0x7f2e07dd2260, updated_return=0x7f2e07dd22f0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_update.cc:830
#13 0x0000000000681803 in mysql_execute_command (thd=0x7f2de73c7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:3747
#14 0x000000000068d168 in mysql_parse (thd=0x7f2de73c7070, rawbuf=0x7f2dde022088 "UPDATE t SET b=1", length=16, parser_state=0x7f2e07dd2fa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#15 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7f2de73c7070, packet=0x7f2de73cd071 "UPDATE t SET b=1", packet_length=16) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#16 0x000000000067a341 in do_command (thd=0x7f2de73c7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#17 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7f2de7385070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#18 0x00000000007b898c in handle_one_connection (arg=0x7f2de7385070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#19 0x00007f2e0664f6fa in start_thread (arg=0x7f2e07dd4700) at pthread_create.c:333
#20 0x00007f2e05cfcb5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

### Links
* [Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/5.7/en/innodb-index-types.html)
* [InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/5.7/en/innodb-multi-versioning.html)