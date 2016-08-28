##### Problem description: [A little fun with InnoDB multi-versioning](https://blog.jcole.us/2014/04/16/a-little-fun-with-innodb-multi-versioning/)

## Stack analysis
### Script
```
#!/usr/bin/env ruby
require "mysql"

m = Mysql.new("127.0.0.1", "root", "", "test", 33060)
# m.query("DROP TABLE IF EXISTS t")
# m.query("CREATE TABLE t (a INT UNSIGNED NOT NULL, b INT UNSIGNED NOT NULL, PRIMARY KEY (a)) ENGINE=InnoDB")

m.query("START TRANSACTION")

x = 3
(1..x).each do |i|
    m.query("INSERT INTO t (a, b) VALUES (#{i}, 0)")
    puts "Inserted #{i} rows..." if i % 10000 == 0
end

(1..10).each do |i|
    m.query("UPDATE t SET b=#{i}")
    puts "Updated #{i} times..."
end

sleep 1000000
```
### Read/Write UNDO records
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

Inside `btr_cur_ins_lock_and_undo` sets rollback pointer:
```
	if (!(flags & BTR_KEEP_SYS_FLAG)) {

		row_upd_index_entry_sys_field(entry, index,
					      DATA_ROLL_PTR, roll_ptr);
	}
```

#### UPDATE t SET b=#{i}d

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

#### select * from t;
##### These repeat sequentially in loop:
```
#0  trx_undo_rec_get_pars (undo_rec=0x7fe5ffa37f78 "\005M\034\036\024", type=0x7fe618da8960, cmpl_info=0x7fe618da8998, updated_extern=0x7fe618da8956, undo_no=0x7fe618da8968, table_id=0x7fe618da8970) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:298
#1  0x0000000000c1f1ee in trx_undo_prev_version_build (index_rec=0x7fe6084f007d "", index_mtr=0x7fe618da8f70, rec=0x7fe6084f007d "", index=0x7fe61604ea78, offsets=0x7fe618da8c50, heap=0x7fe5ffa37f00, old_vers=0x7fe618da8a40) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1545
#2  0x0000000000bee2ea in row_vers_build_for_consistent_read (rec=0x7fe6084f007d "", mtr=0x7fe618da8f70, index=0x7fe61604ea78, offsets=0x7fe618da8b70, view=0x7fe5ed4140e0, offset_heap=0x7fe618da8b68, in_heap=0x7fe5ed4a0140, old_vers=0x7fe618da8b78) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0vers.cc:587
#3  0x0000000000bd443f in row_sel_build_prev_vers_for_mysql (read_view=0x7fe5ed4140e0, clust_index=0x7fe61604ea78, prebuilt=0x7fe5eecdd078, rec=0x7fe6084f007d "", offsets=0x7fe618da8b70, offset_heap=0x7fe618da8b68, old_vers=0x7fe618da8b78, mtr=0x7fe618da8f70) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:3004
#4  0x0000000000bd7825 in row_search_for_mysql (buf=0x7fe61602b588 "\377", mode=1, prebuilt=0x7fe5eecdd078, match_mode=0, direction=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:4635
#5  0x0000000000a93da9 in ha_innobase::index_read (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377", key_ptr=0x0, key_len=0, find_flag=HA_READ_AFTER_KEY) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:9836
#6  0x0000000000a94e77 in ha_innobase::index_first (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10261
#7  0x0000000000a95093 in ha_innobase::rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10356
#8  0x00000000008ca327 in handler::ha_rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:2577
#9  0x0000000000a0f377 in rr_sequential (info=0x7fe5ed423bc8) at /home/midenok/src/mariadb/mariadb_10.2/sql/records.cc:470
#10 0x00000000006edb40 in join_init_read_record (tab=0x7fe5ed423b08) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:19215
#11 0x00000000006eb8a9 in sub_select (join=0x7fe5ed422938, join_tab=0x7fe5ed423b08, end_of_records=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:18300
#12 0x00000000006eb0c5 in do_select (join=0x7fe5ed422938, fields=0x7fe5ffaca2a0, table=0x0, procedure=0x0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:17958
#13 0x00000000006c5217 in JOIN::exec_inner (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3228
#14 0x00000000006c24a5 in JOIN::exec (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:2518
#15 0x00000000006c5b29 in mysql_select (thd=Reading in symbols for /home/midenok/src/mariadb/mariadb_10.2/sql/sql_class.cc...done.
0x7fe5ffac6070, rref_pointer_array=0x7fe5ffaca400, tables=0x7fe5ed422250, wild_num=1, fields=..., conds=Reading in symbols for /home/midenok/src/mariadb/mariadb_10.2/sql/item.cc...done.
0x0, og_num=0, order=0x0, group=0x0, having=0x0, proc_param=0x0, select_options=2147748608, result=0x7fe5ed422918, unit=Reading in symbols for /home/midenok/src/mariadb/mariadb_10.2/sql/sql_lex.cc...done.
0x7fe5ffac9a88, select_lex=0x7fe5ffaca188) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3451
#16 0x00000000006bb2a4 in handle_select (thd=0x7fe5ffac6070, lex=0x7fe5ffac99c0, result=0x7fe5ed422918, setup_tables_done_option=0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:384
#17 0x000000000068988d in execute_sqlcom_select (thd=0x7fe5ffac6070, all_tables=0x7fe5ed422250) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:5894
#18 0x000000000067f4db in mysql_execute_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:2960
#19 0x000000000068d168 in mysql_parse (thd=0x7fe5ffac6070, rawbuf=0x7fe5ed422088 "select * from t", length=15, parser_state=0x7fe618daafa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#20 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fe5ffac6070, packet=0x7fe5ffacc071 "", packet_length=15) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#21 0x000000000067a341 in do_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#22 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#23 0x00000000007b898c in handle_one_connection (arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#24 0x00007fe6176586fa in start_thread (arg=0x7fe618dac700) at pthread_create.c:333
#25 0x00007fe616d05b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

```
	ptr = trx_undo_rec_get_pars(undo_rec, &type, &cmpl_info,
				    &dummy_extern, &undo_no, &table_id);

type: 12
cmpl_info: 1
table_id: 20

undo_no: 30
undo_no: 27
undo_no: 24
...
undo_no: 3 (10-th)
undo_no: 31
undo_no: 28
...
undo_no: 4 (20-th)
undo_no: 32
...
undo_no: 5 (30-th)
...
```

```
#0  trx_undo_update_rec_get_sys_cols (ptr=0x7fe5ffa37f7d "", trx_id=0x7fe618da8978, roll_ptr=0x7fe618da8980, info_bits=0x7fe618da8990) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:867
#1  0x0000000000c1f22b in trx_undo_prev_version_build (index_rec=0x7fe6084f007d "", index_mtr=0x7fe618da8f70, rec=0x7fe6084f007d "", index=0x7fe61604ea78, offsets=0x7fe618da8c50, heap=0x7fe5ffa37f00, old_vers=0x7fe618da8a40) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1555
#2  0x0000000000bee2ea in row_vers_build_for_consistent_read (rec=0x7fe6084f007d "", mtr=0x7fe618da8f70, index=0x7fe61604ea78, offsets=0x7fe618da8b70, view=0x7fe5ed4140e0, offset_heap=0x7fe618da8b68, in_heap=0x7fe5ed4a0140, old_vers=0x7fe618da8b78) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0vers.cc:587
#3  0x0000000000bd443f in row_sel_build_prev_vers_for_mysql (read_view=0x7fe5ed4140e0, clust_index=0x7fe61604ea78, prebuilt=0x7fe5eecdd078, rec=0x7fe6084f007d "", offsets=0x7fe618da8b70, offset_heap=0x7fe618da8b68, old_vers=0x7fe618da8b78, mtr=0x7fe618da8f70) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:3004
#4  0x0000000000bd7825 in row_search_for_mysql (buf=0x7fe61602b588 "\377", mode=1, prebuilt=0x7fe5eecdd078, match_mode=0, direction=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:4635
#5  0x0000000000a93da9 in ha_innobase::index_read (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377", key_ptr=0x0, key_len=0, find_flag=HA_READ_AFTER_KEY) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:9836
#6  0x0000000000a94e77 in ha_innobase::index_first (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10261
#7  0x0000000000a95093 in ha_innobase::rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10356
#8  0x00000000008ca327 in handler::ha_rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:2577
#9  0x0000000000a0f377 in rr_sequential (info=0x7fe5ed423bc8) at /home/midenok/src/mariadb/mariadb_10.2/sql/records.cc:470
#10 0x00000000006edb40 in join_init_read_record (tab=0x7fe5ed423b08) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:19215
#11 0x00000000006eb8a9 in sub_select (join=0x7fe5ed422938, join_tab=0x7fe5ed423b08, end_of_records=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:18300
#12 0x00000000006eb0c5 in do_select (join=0x7fe5ed422938, fields=0x7fe5ffaca2a0, table=0x0, procedure=0x0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:17958
#13 0x00000000006c5217 in JOIN::exec_inner (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3228
#14 0x00000000006c24a5 in JOIN::exec (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:2518
#15 0x00000000006c5b29 in mysql_select (thd=0x7fe5ffac6070, rref_pointer_array=0x7fe5ffaca400, tables=0x7fe5ed422250, wild_num=1, fields=..., conds=0x0, og_num=0, order=0x0, group=0x0, having=0x0, proc_param=0x0, select_options=2147748608, result=0x7fe5ed422918, unit=0x7fe5ffac9a88, select_lex=0x7fe5ffaca188) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3451
#16 0x00000000006bb2a4 in handle_select (thd=0x7fe5ffac6070, lex=0x7fe5ffac99c0, result=0x7fe5ed422918, setup_tables_done_option=0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:384
#17 0x000000000068988d in execute_sqlcom_select (thd=0x7fe5ffac6070, all_tables=0x7fe5ed422250) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:5894
#18 0x000000000067f4db in mysql_execute_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:2960
#19 0x000000000068d168 in mysql_parse (thd=0x7fe5ffac6070, rawbuf=0x7fe5ed422088 "select * from t", length=15, parser_state=0x7fe618daafa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#20 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fe5ffac6070, packet=0x7fe5ffacc071 "", packet_length=15) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#21 0x000000000067a341 in do_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#22 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#23 0x00000000007b898c in handle_one_connection (arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#24 0x00007fe6176586fa in start_thread (arg=0x7fe618dac700) at pthread_create.c:333
#25 0x00007fe616d05b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

```
#0  trx_undo_rec_get_col_val (ptr=0x7fe5ffa37f8a "\004", field=0x7fe618da88d0, len=0x7fe618da88d8, orig_len=0x7fe618da88e0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:331
#1  0x0000000000c1cbba in trx_undo_rec_skip_row_ref (ptr=0x7fe5ffa37f8a "\004", index=0x7fe61604ea78) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:443
#2  0x0000000000c1f245 in trx_undo_prev_version_build (index_rec=0x7fe6084f007d "", index_mtr=0x7fe618da8f70, rec=0x7fe6084f007d "", index=0x7fe61604ea78, offsets=0x7fe618da8c50, heap=0x7fe5ffa37f00, old_vers=0x7fe618da8a40) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1579
#3  0x0000000000bee2ea in row_vers_build_for_consistent_read (rec=0x7fe6084f007d "", mtr=0x7fe618da8f70, index=0x7fe61604ea78, offsets=0x7fe618da8b70, view=0x7fe5ed4140e0, offset_heap=0x7fe618da8b68, in_heap=0x7fe5ed4a0140, old_vers=0x7fe618da8b78) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0vers.cc:587
#4  0x0000000000bd443f in row_sel_build_prev_vers_for_mysql (read_view=0x7fe5ed4140e0, clust_index=0x7fe61604ea78, prebuilt=0x7fe5eecdd078, rec=0x7fe6084f007d "", offsets=0x7fe618da8b70, offset_heap=0x7fe618da8b68, old_vers=0x7fe618da8b78, mtr=0x7fe618da8f70) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:3004
#5  0x0000000000bd7825 in row_search_for_mysql (buf=0x7fe61602b588 "\377", mode=1, prebuilt=0x7fe5eecdd078, match_mode=0, direction=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:4635
#6  0x0000000000a93da9 in ha_innobase::index_read (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377", key_ptr=0x0, key_len=0, find_flag=HA_READ_AFTER_KEY) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:9836
#7  0x0000000000a94e77 in ha_innobase::index_first (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10261
#8  0x0000000000a95093 in ha_innobase::rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10356
#9  0x00000000008ca327 in handler::ha_rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:2577
#10 0x0000000000a0f377 in rr_sequential (info=0x7fe5ed423bc8) at /home/midenok/src/mariadb/mariadb_10.2/sql/records.cc:470
#11 0x00000000006edb40 in join_init_read_record (tab=0x7fe5ed423b08) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:19215
#12 0x00000000006eb8a9 in sub_select (join=0x7fe5ed422938, join_tab=0x7fe5ed423b08, end_of_records=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:18300
#13 0x00000000006eb0c5 in do_select (join=0x7fe5ed422938, fields=0x7fe5ffaca2a0, table=0x0, procedure=0x0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:17958
#14 0x00000000006c5217 in JOIN::exec_inner (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3228
#15 0x00000000006c24a5 in JOIN::exec (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:2518
#16 0x00000000006c5b29 in mysql_select (thd=0x7fe5ffac6070, rref_pointer_array=0x7fe5ffaca400, tables=0x7fe5ed422250, wild_num=1, fields=..., conds=0x0, og_num=0, order=0x0, group=0x0, having=0x0, proc_param=0x0, select_options=2147748608, result=0x7fe5ed422918, unit=0x7fe5ffac9a88, select_lex=0x7fe5ffaca188) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3451
#17 0x00000000006bb2a4 in handle_select (thd=0x7fe5ffac6070, lex=0x7fe5ffac99c0, result=0x7fe5ed422918, setup_tables_done_option=0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:384
#18 0x000000000068988d in execute_sqlcom_select (thd=0x7fe5ffac6070, all_tables=0x7fe5ed422250) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:5894
#19 0x000000000067f4db in mysql_execute_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:2960
#20 0x000000000068d168 in mysql_parse (thd=0x7fe5ffac6070, rawbuf=0x7fe5ed422088 "select * from t", length=15, parser_state=0x7fe618daafa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#21 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fe5ffac6070, packet=0x7fe5ffacc071 "", packet_length=15) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#22 0x000000000067a341 in do_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#23 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#24 0x00000000007b898c in handle_one_connection (arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#25 0x00007fe6176586fa in start_thread (arg=0x7fe618dac700) at pthread_create.c:333
#26 0x00007fe616d05b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

```
#0  trx_undo_update_rec_get_field_no (ptr=0x7fe5ffa37f90 "\003\004", field_no=0x7fe618da88a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:907
#1  0x0000000000c1de6b in trx_undo_update_rec_get_update (ptr=0x7fe5ffa37f90 "\003\004", index=0x7fe61604ea78, type=12, trx_id=8454, roll_ptr=1407375958607053, info_bits=0, trx=0x0, heap=0x7fe5ffa37f00, upd=0x7fe618da8988) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:992
#2  0x0000000000c1f27d in trx_undo_prev_version_build (index_rec=0x7fe6084f007d "", index_mtr=0x7fe618da8f70, rec=0x7fe6084f007d "", index=0x7fe61604ea78, offsets=0x7fe618da8c50, heap=0x7fe5ffa37f00, old_vers=0x7fe618da8a40) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1583
#3  0x0000000000bee2ea in row_vers_build_for_consistent_read (rec=0x7fe6084f007d "", mtr=0x7fe618da8f70, index=0x7fe61604ea78, offsets=0x7fe618da8b70, view=0x7fe5ed4140e0, offset_heap=0x7fe618da8b68, in_heap=0x7fe5ed4a0140, old_vers=0x7fe618da8b78) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0vers.cc:587
#4  0x0000000000bd443f in row_sel_build_prev_vers_for_mysql (read_view=0x7fe5ed4140e0, clust_index=0x7fe61604ea78, prebuilt=0x7fe5eecdd078, rec=0x7fe6084f007d "", offsets=0x7fe618da8b70, offset_heap=0x7fe618da8b68, old_vers=0x7fe618da8b78, mtr=0x7fe618da8f70) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:3004
#5  0x0000000000bd7825 in row_search_for_mysql (buf=0x7fe61602b588 "\377", mode=1, prebuilt=0x7fe5eecdd078, match_mode=0, direction=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:4635
#6  0x0000000000a93da9 in ha_innobase::index_read (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377", key_ptr=0x0, key_len=0, find_flag=HA_READ_AFTER_KEY) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:9836
#7  0x0000000000a94e77 in ha_innobase::index_first (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10261
#8  0x0000000000a95093 in ha_innobase::rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10356
#9  0x00000000008ca327 in handler::ha_rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:2577
#10 0x0000000000a0f377 in rr_sequential (info=0x7fe5ed423bc8) at /home/midenok/src/mariadb/mariadb_10.2/sql/records.cc:470
#11 0x00000000006edb40 in join_init_read_record (tab=0x7fe5ed423b08) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:19215
#12 0x00000000006eb8a9 in sub_select (join=0x7fe5ed422938, join_tab=0x7fe5ed423b08, end_of_records=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:18300
#13 0x00000000006eb0c5 in do_select (join=0x7fe5ed422938, fields=0x7fe5ffaca2a0, table=0x0, procedure=0x0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:17958
#14 0x00000000006c5217 in JOIN::exec_inner (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3228
#15 0x00000000006c24a5 in JOIN::exec (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:2518
#16 0x00000000006c5b29 in mysql_select (thd=0x7fe5ffac6070, rref_pointer_array=0x7fe5ffaca400, tables=0x7fe5ed422250, wild_num=1, fields=..., conds=0x0, og_num=0, order=0x0, group=0x0, having=0x0, proc_param=0x0, select_options=2147748608, result=0x7fe5ed422918, unit=0x7fe5ffac9a88, select_lex=0x7fe5ffaca188) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3451
#17 0x00000000006bb2a4 in handle_select (thd=0x7fe5ffac6070, lex=0x7fe5ffac99c0, result=0x7fe5ed422918, setup_tables_done_option=0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:384
#18 0x000000000068988d in execute_sqlcom_select (thd=0x7fe5ffac6070, all_tables=0x7fe5ed422250) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:5894
#19 0x000000000067f4db in mysql_execute_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:2960
#20 0x000000000068d168 in mysql_parse (thd=0x7fe5ffac6070, rawbuf=0x7fe5ed422088 "select * from t", length=15, parser_state=0x7fe618daafa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#21 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fe5ffac6070, packet=0x7fe5ffacc071 "", packet_length=15) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#22 0x000000000067a341 in do_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#23 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#24 0x00000000007b898c in handle_one_connection (arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#25 0x00007fe6176586fa in start_thread (arg=0x7fe618dac700) at pthread_create.c:333
#26 0x00007fe616d05b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

```
#0  trx_undo_rec_get_col_val (ptr=0x7fe5ffa37f91 "\004", field=0x7fe618da8898, len=0x7fe618da88a0, orig_len=0x7fe618da88b0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:331
#1  0x0000000000c1dfbc in trx_undo_update_rec_get_update (ptr=0x7fe5ffa37f91 "\004", index=0x7fe61604ea78, type=12, trx_id=8454, roll_ptr=1407375958607053, info_bits=0, trx=0x0, heap=0x7fe5ffa37f00, upd=0x7fe618da8988) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1019
#2  0x0000000000c1f27d in trx_undo_prev_version_build (index_rec=0x7fe6084f007d "", index_mtr=0x7fe618da8f70, rec=0x7fe6084f007d "", index=0x7fe61604ea78, offsets=0x7fe618da8c50, heap=0x7fe5ffa37f00, old_vers=0x7fe618da8a40) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1583
#3  0x0000000000bee2ea in row_vers_build_for_consistent_read (rec=0x7fe6084f007d "", mtr=0x7fe618da8f70, index=0x7fe61604ea78, offsets=0x7fe618da8b70, view=0x7fe5ed4140e0, offset_heap=0x7fe618da8b68, in_heap=0x7fe5ed4a0140, old_vers=0x7fe618da8b78) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0vers.cc:587
#4  0x0000000000bd443f in row_sel_build_prev_vers_for_mysql (read_view=0x7fe5ed4140e0, clust_index=0x7fe61604ea78, prebuilt=0x7fe5eecdd078, rec=0x7fe6084f007d "", offsets=0x7fe618da8b70, offset_heap=0x7fe618da8b68, old_vers=0x7fe618da8b78, mtr=0x7fe618da8f70) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:3004
#5  0x0000000000bd7825 in row_search_for_mysql (buf=0x7fe61602b588 "\377", mode=1, prebuilt=0x7fe5eecdd078, match_mode=0, direction=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0sel.cc:4635
#6  0x0000000000a93da9 in ha_innobase::index_read (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377", key_ptr=0x0, key_len=0, find_flag=HA_READ_AFTER_KEY) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:9836
#7  0x0000000000a94e77 in ha_innobase::index_first (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10261
#8  0x0000000000a95093 in ha_innobase::rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:10356
#9  0x00000000008ca327 in handler::ha_rnd_next (this=0x7fe5eec57088, buf=0x7fe61602b588 "\377") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:2577
#10 0x0000000000a0f377 in rr_sequential (info=0x7fe5ed423bc8) at /home/midenok/src/mariadb/mariadb_10.2/sql/records.cc:470
#11 0x00000000006edb40 in join_init_read_record (tab=0x7fe5ed423b08) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:19215
#12 0x00000000006eb8a9 in sub_select (join=0x7fe5ed422938, join_tab=0x7fe5ed423b08, end_of_records=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:18300
#13 0x00000000006eb0c5 in do_select (join=0x7fe5ed422938, fields=0x7fe5ffaca2a0, table=0x0, procedure=0x0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:17958
#14 0x00000000006c5217 in JOIN::exec_inner (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3228
#15 0x00000000006c24a5 in JOIN::exec (this=0x7fe5ed422938) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:2518
#16 0x00000000006c5b29 in mysql_select (thd=0x7fe5ffac6070, rref_pointer_array=0x7fe5ffaca400, tables=0x7fe5ed422250, wild_num=1, fields=..., conds=0x0, og_num=0, order=0x0, group=0x0, having=0x0, proc_param=0x0, select_options=2147748608, result=0x7fe5ed422918, unit=0x7fe5ffac9a88, select_lex=0x7fe5ffaca188) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:3451
#17 0x00000000006bb2a4 in handle_select (thd=0x7fe5ffac6070, lex=0x7fe5ffac99c0, result=0x7fe5ed422918, setup_tables_done_option=0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_select.cc:384
#18 0x000000000068988d in execute_sqlcom_select (thd=0x7fe5ffac6070, all_tables=0x7fe5ed422250) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:5894
#19 0x000000000067f4db in mysql_execute_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:2960
#20 0x000000000068d168 in mysql_parse (thd=0x7fe5ffac6070, rawbuf=0x7fe5ed422088 "select * from t", length=15, parser_state=0x7fe618daafa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#21 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fe5ffac6070, packet=0x7fe5ffacc071 "", packet_length=15) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#22 0x000000000067a341 in do_command (thd=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#23 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#24 0x00000000007b898c in handle_one_connection (arg=0x7fe5ffac6070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#25 0x00007fe6176586fa in start_thread (arg=0x7fe618dac700) at pthread_create.c:333
#26 0x00007fe616d05b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

### Transaction abort
#### After 1 record inserted
```
#0  row_undo (node=0x7f9f07c37078, thr=0x7f9f10fd2040) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0undo.cc:303
#1  0x0000000000bdbf43 in row_undo_step (thr=0x7f9f10fd2040) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0undo.cc:350
#2  0x0000000000b6076e in que_thr_step (thr=0x7f9f10fd2040) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/que/que0que.cc:1087
#3  0x0000000000b6099d in que_run_threads_low (thr=0x7f9f10fd2040) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/que/que0que.cc:1151
#4  0x0000000000b60b3f in que_run_threads (thr=0x7f9f10fd2040) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/que/que0que.cc:1192
#5  0x0000000000c216a9 in trx_rollback_to_savepoint_low (trx=0x7f9f07cd9678, savept=0x0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0roll.cc:117
#6  0x0000000000c21a0e in trx_rollback_for_mysql_low (trx=0x7f9f07cd9678) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0roll.cc:180
#7  0x0000000000c21d3e in trx_rollback_for_mysql (trx=0x7f9f07cd9678) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0roll.cc:211
#8  0x0000000000a8a628 in innobase_rollback (hton=0x7f9f2ec58cf0, thd=0x7f9f18774070, rollback_trx=true) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:4945
#9  0x00000000008c78b8 in ha_rollback_trans (thd=0x7f9f18774070, all=true) at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:1658
#10 0x00000000007ce251 in trans_rollback (thd=0x7f9f18774070) at /home/midenok/src/mariadb/mariadb_10.2/sql/transaction.cc:343
#11 0x000000000063ad7c in THD::cleanup (this=0x7f9f18774070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_class.cc:1587
#12 0x00000000005abdca in thd_cleanup (thd=0x7f9f18774070) at /home/midenok/src/mariadb/mariadb_10.2/sql/mysqld.cc:2813
#13 0x00000000005abfce in unlink_thd (thd=0x7f9f18774070) at /home/midenok/src/mariadb/mariadb_10.2/sql/mysqld.cc:2897
#14 0x00000000005ac419 in one_thread_per_connection_end (thd=0x7f9f18774070, put_in_cache=true) at /home/midenok/src/mariadb/mariadb_10.2/sql/mysqld.cc:3025
#15 0x00000000007b8d62 in do_handle_one_connection (thd_arg=0x7f9f186bb070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1369
#16 0x00000000007b898c in handle_one_connection (arg=0x7f9f186bb070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#17 0x00007f9f301096fa in start_thread (arg=0x7f9f3188e700) at pthread_create.c:333
#18 0x00007f9f2f7b6b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

#### After some X rollbacks
```
Thread 18 "mysqld" hit Breakpoint 4, trx_purge_attach_undo_recs (n_purge_threads=1, purge_sys=0x7f9f2ec4d278, limit=0x7f9f2ec4d3c8, batch_size=300) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0purge.cc:1051
1051                            ib_vector_push(node->undo_recs, purge_rec);
#0  trx_purge_attach_undo_recs (n_purge_threads=1, purge_sys=0x7f9f2ec4d278, limit=0x7f9f2ec4d3c8, batch_size=300) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0purge.cc:1051
#1  0x0000000000c15f97 in trx_purge (n_purge_threads=1, batch_size=300, truncate=false) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0purge.cc:1220
#2  0x0000000000bf8985 in srv_do_purge (n_threads=1, n_total_purged=0x7f9f0dffbe90) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/srv/srv0srv.cc:3437
#3  0x0000000000bf906e in srv_purge_coordinator_thread (arg=0x0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/srv/srv0srv.cc:3617
#4  0x00007f9f301096fa in start_thread (arg=0x7f9f0dffc700) at pthread_create.c:333
#5  0x00007f9f2f7b6b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

Purge thread is suspended here:
```
   3600                 if (srv_shutdown_state == SRV_SHUTDOWN_NONE
   3601                     && (purge_sys->state == PURGE_STATE_STOP
   3602                         || n_total_purged == 0)) {
   3603
   3604                         srv_purge_coordinator_suspend(slot, rseg_history_len);
   3605                 }
```

Purge thread is awaken here:
```
#0  srv_wake_purge_thread_if_not_active () at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/srv/srv0srv.cc:2737
#1  0x0000000000c13ea1 in trx_purge_add_update_undo_to_history (trx=0x7f77b1cc3678, undo_page=0x7f77cb7a8000 "\320\326", <incomplete sequence \372\216>, mtr=0x7f77dbce6610) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0purge.cc:268
#2  0x0000000000c38ddc in trx_undo_update_cleanup (trx=0x7f77b1cc3678, undo_page=0x7f77cb7a8000 "\320\326", <incomplete sequence \372\216>, mtr=0x7f77dbce6610) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0undo.cc:1934
#3  0x0000000000c2f8fa in trx_write_serialisation_history (trx=0x7f77b1cc3678, mtr=0x7f77dbce6610) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0trx.cc:1225
#4  0x0000000000c30a6f in trx_commit_low (trx=0x7f77b1cc3678, mtr=0x7f77dbce6610) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0trx.cc:1626
#5  0x0000000000c30b34 in trx_commit (trx=0x7f77b1cc3678) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0trx.cc:1673
#6  0x0000000000c23f04 in trx_rollback_finish (trx=0x7f77b1cc3678) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0roll.cc:1338
#7  0x0000000000c216d4 in trx_rollback_to_savepoint_low (trx=0x7f77b1cc3678, savept=0x0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0roll.cc:125
#8  0x0000000000c21a0e in trx_rollback_for_mysql_low (trx=0x7f77b1cc3678) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0roll.cc:180
#9  0x0000000000c21d3e in trx_rollback_for_mysql (trx=0x7f77b1cc3678) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0roll.cc:211
#10 0x0000000000a8a628 in innobase_rollback (hton=0x7f77d9058cf0, thd=0x7f77c2abd070, rollback_trx=true) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:4945
#11 0x00000000008c78b8 in ha_rollback_trans (thd=0x7f77c2abd070, all=true) at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:1658
#12 0x00000000007ce251 in trans_rollback (thd=0x7f77c2abd070) at /home/midenok/src/mariadb/mariadb_10.2/sql/transaction.cc:343
#13 0x000000000063ad7c in THD::cleanup (this=0x7f77c2abd070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_class.cc:1587
#14 0x00000000005abdca in thd_cleanup (thd=0x7f77c2abd070) at /home/midenok/src/mariadb/mariadb_10.2/sql/mysqld.cc:2813
#15 0x00000000005abfce in unlink_thd (thd=0x7f77c2abd070) at /home/midenok/src/mariadb/mariadb_10.2/sql/mysqld.cc:2897
#16 0x00000000005ac419 in one_thread_per_connection_end (thd=0x7f77c2abd070, put_in_cache=true) at /home/midenok/src/mariadb/mariadb_10.2/sql/mysqld.cc:3025
#17 0x00000000007b8d62 in do_handle_one_connection (thd_arg=0x7f77c2abd070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1369
#18 0x00000000007b898c in handle_one_connection (arg=0x7f77c2abd070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#19 0x00007f77da5626fa in start_thread (arg=0x7f77dbce7700) at pthread_create.c:333
#20 0x00007f77d9c0fb5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

### Write REDO log record
#### On INSERT
```
#0  mlog_open_and_write_index (mtr=0x7fadee929060, rec=0x7fadde0ac07d "", index=0x7fadc9c4cc78, type=38 '&', size=274) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/mtr/mtr0log.cc:461
#1  0x0000000000b38caa in page_cur_insert_rec_write_log (insert_rec=0x7fadde0ac07d "", rec_size=26, cursor_rec=0x7fadde0ac063 "infimum", index=0x7fadc9c4cc78, mtr=0x7fadee929060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/page/page0cur.cc:656
#2  0x0000000000b3a2f6 in page_cur_insert_rec_low (current_rec=0x7fadde0ac063 "infimum", index=0x7fadc9c4cc78, rec=0x7fadc4cde67d "", offsets=0x7fadc4cde698, mtr=0x7fadee929060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/page/page0cur.cc:1156
#3  0x0000000000c62123 in page_cur_tuple_insert (cursor=0x7fadee928fe8, tuple=0x7fadc4cbb378, index=0x7fadc9c4cc78, offsets=0x7fadee928f98, heap=0x7fadee928fa8, n_ext=0, mtr=0x7fadee929060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/include/page0cur.ic:291
#4  0x0000000000c666a9 in btr_cur_optimistic_insert (flags=0, cursor=0x7fadee928fe0, offsets=0x7fadee928f98, heap=0x7fadee928fa8, entry=0x7fadc4cbb378, rec=0x7fadee928fb0, big_rec=0x7fadee928fa0, n_ext=0, thr=0x7fadc4cdd7a8, mtr=0x7fadee929060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1574
#5  0x0000000000b8bb26 in row_ins_clust_index_entry_low (flags=0, mode=2, index=0x7fadc9c4cc78, n_uniq=1, entry=0x7fadc4cbb378, n_ext=0, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:2558
#6  0x0000000000b8ccbe in row_ins_clust_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8, n_ext=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3001
#7  0x0000000000b8cfce in row_ins_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3099
#8  0x0000000000b8d292 in row_ins_index_entry_step (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3176
#9  0x0000000000b8d5b4 in row_ins (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3316
#10 0x0000000000b8d90e in row_ins_step (thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3441
#11 0x0000000000ba687c in row_insert_for_mysql (mysql_rec=0x7fadebc2b088 "\377\001", prebuilt=0x7fadc4cdd078) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0mysql.cc:1375
#12 0x0000000000a916bb in ha_innobase::write_row (this=0x7fadc4c57088, record=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:8720
#13 0x00000000008d27df in handler::ha_write_row (this=0x7fadc4c57088, buf=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:5881
#14 0x000000000065f22b in write_record (thd=0x7fadcdfcc070, table=0x7fadc4c98e70, info=0x7fadee929eb0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:1882
#15 0x000000000065cc6a in mysql_insert (thd=0x7fadcdfcc070, table_list=0x7fadc4c22180, fields=..., values_list=..., update_fields=..., update_values=..., duplic=DUP_ERROR, ignore=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:991
#16 0x0000000000681e7a in mysql_execute_command (thd=0x7fadcdfcc070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:3894
#17 0x000000000068d168 in mysql_parse (thd=0x7fadcdfcc070, rawbuf=0x7fadc4c22088 "INSERT INTO t (a, b) VALUES (1, 0)", length=34, parser_state=0x7fadee92afa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#18 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fadcdfcc070, packet=0x7fadcdfd2071 "INSERT INTO t (a, b) VALUES (1, 0)", packet_length=34) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#19 0x000000000067a341 in do_command (thd=0x7fadcdfcc070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#20 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#21 0x00000000007b898c in handle_one_connection (arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#22 0x00007faded1a76fa in start_thread (arg=0x7fadee92c700) at pthread_create.c:333
#23 0x00007fadec854b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

#### On UPDATE
```
#0  mlog_open_and_write_index (mtr=0x7fadee928e50, rec=0x7fadde0ac07d "", index=0x7fadc9c4cc78, type=41 ')', size=280) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/mtr/mtr0log.cc:461
#1  0x0000000000c673ba in btr_cur_update_in_place_log (flags=2, rec=0x7fadde0ac07d "", index=0x7fadc9c4cc78, update=0x7fadc4cddbd8, trx_id=25876, roll_ptr=3659174720570443, mtr=0x7fadee928e50) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1931
#2  0x0000000000c67ef3 in btr_cur_update_in_place (flags=2, cursor=0x7fadc4c0e7f8, offsets=0x7fadee928b30, update=0x7fadc4cddbd8, cmpl_info=1, thr=0x7fadc4cddd80, trx_id=25876, mtr=0x7fadee928e50) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:2266
#3  0x0000000000c6840e in btr_cur_optimistic_update (flags=2, cursor=0x7fadc4c0e7f8, offsets=0x7fadee928a38, heap=0x7fadee928ae0, update=0x7fadc4cddbd8, cmpl_info=1, thr=0x7fadc4cddd80, trx_id=25876, mtr=0x7fadee928e50) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:2382
#4  0x0000000000be60e4 in row_upd_clust_rec (node=0x7fadc4cddad0, index=0x7fadc9c4cc78, offsets=0x7fadee928b30, offsets_heap=0x7fadee928ae0, thr=0x7fadc4cddd80, mtr=0x7fadee928e50) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0upd.cc:2380
#5  0x0000000000be6dfa in row_upd_clust_step (node=0x7fadc4cddad0, thr=0x7fadc4cddd80) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0upd.cc:2756
#6  0x0000000000be706d in row_upd (node=0x7fadc4cddad0, thr=0x7fadc4cddd80) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0upd.cc:2846
#7  0x0000000000be74e3 in row_upd_step (thr=0x7fadc4cddd80) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0upd.cc:2998
#8  0x0000000000ba756b in row_update_for_mysql (mysql_rec=0x7fadebc2b098 "\377\001", prebuilt=0x7fadc4cdd078) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0mysql.cc:1812
#9  0x0000000000a92df9 in ha_innobase::update_row (this=0x7fadc4c57088, old_row=0x7fadebc2b098 "\377\001", new_row=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:9341
#10 0x00000000008d2afb in handler::ha_update_row (this=0x7fadc4c57088, old_data=0x7fadebc2b098 "\377\001", new_data=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:5914
#11 0x000000000076064f in mysql_update (thd=0x7fadcdfcc070, table_list=0x7fadc4c22158, fields=..., values=..., conds=0x0, order_num=0, order=0x0, limit=18446744073709551615, handle_duplicates=DUP_ERROR, ignore=false, found_return=0x7fadee92a260, updated_return=0x7fadee92a2f0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_update.cc:830
#12 0x0000000000681803 in mysql_execute_command (thd=0x7fadcdfcc070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:3747
#13 0x000000000068d168 in mysql_parse (thd=0x7fadcdfcc070, rawbuf=0x7fadc4c22088 "UPDATE t SET b=1", length=16, parser_state=0x7fadee92afa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#14 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fadcdfcc070, packet=0x7fadcdfd2071 "UPDATE t SET b=1", packet_length=16) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#15 0x000000000067a341 in do_command (thd=0x7fadcdfcc070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#16 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#17 0x00000000007b898c in handle_one_connection (arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#18 0x00007faded1a76fa in start_thread (arg=0x7fadee92c700) at pthread_create.c:333
#19 0x00007fadec854b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

##### In `btr_cur_optimistic_insert` (add UNDO record, then add REDO record):
```
   1553         /* Check locks and write to the undo log, if specified */
   1554         err = btr_cur_ins_lock_and_undo(flags, cursor, entry,
   1555                                         thr, mtr, &inherit);
   1556
   ....         ...
   1569
   1570         /* Now, try the insert */
   1571
   1572         {
   1573                 const rec_t* page_cursor_rec = page_cur_get_rec(page_cursor);
   1574                 *rec = page_cur_tuple_insert(page_cursor, entry, index,
   1575                                              offsets, heap, n_ext, mtr);
   1576                 reorg = page_cursor_rec != page_cur_get_rec(page_cursor);
   1577         }
```

### Commit mini-transaction
#### UNDO record on INSERT
```
#0  mtr_commit (mtr=0x7fadee9279d0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/mtr/mtr0mtr.cc:315
#1  0x0000000000adbe30 in ibuf_mtr_commit (mtr=0x7fadee9279d0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/include/ibuf0ibuf.ic:58
#2  0x0000000000ae60b0 in ibuf_merge_or_delete_for_page (block=0x0, space=0, page_no=16420, zip_size=0, update_ibuf_bitmap=1) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/ibuf/ibuf0ibuf.cc:4713
#3  0x0000000000c9544a in buf_page_create (space=0, offset=16420, zip_size=0, mtr=0x7fadee928330) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/buf/buf0buf.cc:4324
#4  0x0000000000d1f93e in fsp_page_create (space=0, zip_size=0, page_no=16420, mtr=0x7fadee928330, init_mtr=0x7fadee928330) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/fsp/fsp0fsp.cc:1305
#5  0x0000000000d1fee3 in fsp_alloc_free_page (space=0, zip_size=0, hint=0, mtr=0x7fadee928330, init_mtr=0x7fadee928330) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/fsp/fsp0fsp.cc:1442
#6  0x0000000000d23242 in fseg_alloc_free_page_low (space=0, zip_size=0, seg_inode=0x7fadde08a432 "", hint=0, direction=111 'o', mtr=0x7fadee928330, init_mtr=0x7fadee928330) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/fsp/fsp0fsp.cc:2500
#7  0x0000000000d21cac in fseg_create_general (space=0, page=0, byte_offset=60, has_done_reservation=1, mtr=0x7fadee928330) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/fsp/fsp0fsp.cc:2102
#8  0x0000000000c35ae1 in trx_undo_seg_create (rseg=0x7fadebc6e478, rseg_hdr=0x7fadde330026 "\377\377\377\376", type=1, id=0x7fadee9282b0, undo_page=0x7fadee9282b8, mtr=0x7fadee928330) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0undo.cc:477
#9  0x0000000000c3811f in trx_undo_create (trx=0x7fadc4cc3678, rseg=0x7fadebc6e478, type=1, trx_id=25882, xid=0x7fadc4cc3810, undo=0x7fadee928320, mtr=0x7fadee928330) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0undo.cc:1593
#10 0x0000000000c38902 in trx_undo_assign_undo (trx=0x7fadc4cc3678, type=1) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0undo.cc:1788
#11 0x0000000000c1e7f5 in trx_undo_report_row_operation (flags=0, op_type=1, thr=0x7fadc4cdd7a8, index=0x7fadc9c4cc78, clust_entry=0x7fadc4cbb378, update=0x0, cmpl_info=0, rec=0x0, offsets=0x0, roll_ptr=0x7fadee928e00) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1262
#12 0x0000000000c65ebf in btr_cur_ins_lock_and_undo (flags=0, cursor=0x7fadee928fe0, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8, mtr=0x7fadee929060, inherit=0x7fadee928e98) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1331
#13 0x0000000000c665ec in btr_cur_optimistic_insert (flags=0, cursor=0x7fadee928fe0, offsets=0x7fadee928f98, heap=0x7fadee928fa8, entry=0x7fadc4cbb378, rec=0x7fadee928fb0, big_rec=0x7fadee928fa0, n_ext=0, thr=0x7fadc4cdd7a8, mtr=0x7fadee929060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1555
#14 0x0000000000b8bb26 in row_ins_clust_index_entry_low (flags=0, mode=2, index=0x7fadc9c4cc78, n_uniq=1, entry=0x7fadc4cbb378, n_ext=0, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:2558
#15 0x0000000000b8ccbe in row_ins_clust_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8, n_ext=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3001
#16 0x0000000000b8cfce in row_ins_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3099
#17 0x0000000000b8d292 in row_ins_index_entry_step (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3176
#18 0x0000000000b8d5b4 in row_ins (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3316
#19 0x0000000000b8d90e in row_ins_step (thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3441
#20 0x0000000000ba687c in row_insert_for_mysql (mysql_rec=0x7fadebc2b088 "\377\001", prebuilt=0x7fadc4cdd078) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0mysql.cc:1375
#21 0x0000000000a916bb in ha_innobase::write_row (this=0x7fadc4c57088, record=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:8720
#22 0x00000000008d27df in handler::ha_write_row (this=0x7fadc4c57088, buf=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:5881
#23 0x000000000065f22b in write_record (thd=0x7fadcdfd7070, table=0x7fadc4c98e70, info=0x7fadee929eb0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:1882
#24 0x000000000065cc6a in mysql_insert (thd=0x7fadcdfd7070, table_list=0x7fadc4c22180, fields=..., values_list=..., update_fields=..., update_values=..., duplic=DUP_ERROR, ignore=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:991
#25 0x0000000000681e7a in mysql_execute_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:3894
#26 0x000000000068d168 in mysql_parse (thd=0x7fadcdfd7070, rawbuf=0x7fadc4c22088 "INSERT INTO t (a, b) VALUES (1, 0)", length=34, parser_state=0x7fadee92afa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#27 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fadcdfd7070, packet=0x7fadcdfdd071 "INSERT INTO t (a, b) VALUES (1, 0)", packet_length=34) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#28 0x000000000067a341 in do_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#29 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#30 0x00000000007b898c in handle_one_connection (arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#31 0x00007faded1a76fa in start_thread (arg=0x7fadee92c700) at pthread_create.c:333
#32 0x00007fadec854b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

```
#0  mtr_commit (mtr=0x7fadee928330) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/mtr/mtr0mtr.cc:315
#1  0x0000000000c38a51 in trx_undo_assign_undo (trx=0x7fadc4cc3678, type=1) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0undo.cc:1811
#2  0x0000000000c1e7f5 in trx_undo_report_row_operation (flags=0, op_type=1, thr=0x7fadc4cdd7a8, index=0x7fadc9c4cc78, clust_entry=0x7fadc4cbb378, update=0x0, cmpl_info=0, rec=0x0, offsets=0x0, roll_ptr=0x7fadee928e00) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1262
#3  0x0000000000c65ebf in btr_cur_ins_lock_and_undo (flags=0, cursor=0x7fadee928fe0, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8, mtr=0x7fadee929060, inherit=0x7fadee928e98) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1331
#4  0x0000000000c665ec in btr_cur_optimistic_insert (flags=0, cursor=0x7fadee928fe0, offsets=0x7fadee928f98, heap=0x7fadee928fa8, entry=0x7fadc4cbb378, rec=0x7fadee928fb0, big_rec=0x7fadee928fa0, n_ext=0, thr=0x7fadc4cdd7a8, mtr=0x7fadee929060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1555
#5  0x0000000000b8bb26 in row_ins_clust_index_entry_low (flags=0, mode=2, index=0x7fadc9c4cc78, n_uniq=1, entry=0x7fadc4cbb378, n_ext=0, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:2558
#6  0x0000000000b8ccbe in row_ins_clust_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8, n_ext=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3001
#7  0x0000000000b8cfce in row_ins_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3099
#8  0x0000000000b8d292 in row_ins_index_entry_step (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3176
#9  0x0000000000b8d5b4 in row_ins (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3316
#10 0x0000000000b8d90e in row_ins_step (thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3441
#11 0x0000000000ba687c in row_insert_for_mysql (mysql_rec=0x7fadebc2b088 "\377\001", prebuilt=0x7fadc4cdd078) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0mysql.cc:1375
#12 0x0000000000a916bb in ha_innobase::write_row (this=0x7fadc4c57088, record=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:8720
#13 0x00000000008d27df in handler::ha_write_row (this=0x7fadc4c57088, buf=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:5881
#14 0x000000000065f22b in write_record (thd=0x7fadcdfd7070, table=0x7fadc4c98e70, info=0x7fadee929eb0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:1882
#15 0x000000000065cc6a in mysql_insert (thd=0x7fadcdfd7070, table_list=0x7fadc4c22180, fields=..., values_list=..., update_fields=..., update_values=..., duplic=DUP_ERROR, ignore=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:991
#16 0x0000000000681e7a in mysql_execute_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:3894
#17 0x000000000068d168 in mysql_parse (thd=0x7fadcdfd7070, rawbuf=0x7fadc4c22088 "INSERT INTO t (a, b) VALUES (1, 0)", length=34, parser_state=0x7fadee92afa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#18 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fadcdfd7070, packet=0x7fadcdfdd071 "INSERT INTO t (a, b) VALUES (1, 0)", packet_length=34) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#19 0x000000000067a341 in do_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#20 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#21 0x00000000007b898c in handle_one_connection (arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#22 0x00007faded1a76fa in start_thread (arg=0x7fadee92c700) at pthread_create.c:333
#23 0x00007fadec854b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

```
#0  mtr_commit (mtr=0x7fadee9288b0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/mtr/mtr0mtr.cc:315
#1  0x0000000000c1ebcf in trx_undo_report_row_operation (flags=0, op_type=1, thr=0x7fadc4cdd7a8, index=0x7fadc9c4cc78, clust_entry=0x7fadc4cbb378, update=0x0, cmpl_info=0, rec=0x0, offsets=0x0, roll_ptr=0x7fadee928e00) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/trx/trx0rec.cc:1354
#2  0x0000000000c65ebf in btr_cur_ins_lock_and_undo (flags=0, cursor=0x7fadee928fe0, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8, mtr=0x7fadee929060, inherit=0x7fadee928e98) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1331
#3  0x0000000000c665ec in btr_cur_optimistic_insert (flags=0, cursor=0x7fadee928fe0, offsets=0x7fadee928f98, heap=0x7fadee928fa8, entry=0x7fadc4cbb378, rec=0x7fadee928fb0, big_rec=0x7fadee928fa0, n_ext=0, thr=0x7fadc4cdd7a8, mtr=0x7fadee929060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/btr/btr0cur.cc:1555
#4  0x0000000000b8bb26 in row_ins_clust_index_entry_low (flags=0, mode=2, index=0x7fadc9c4cc78, n_uniq=1, entry=0x7fadc4cbb378, n_ext=0, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:2558
#5  0x0000000000b8ccbe in row_ins_clust_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8, n_ext=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3001
#6  0x0000000000b8cfce in row_ins_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3099
#7  0x0000000000b8d292 in row_ins_index_entry_step (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3176
#8  0x0000000000b8d5b4 in row_ins (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3316
#9  0x0000000000b8d90e in row_ins_step (thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3441
#10 0x0000000000ba687c in row_insert_for_mysql (mysql_rec=0x7fadebc2b088 "\377\001", prebuilt=0x7fadc4cdd078) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0mysql.cc:1375
#11 0x0000000000a916bb in ha_innobase::write_row (this=0x7fadc4c57088, record=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:8720
#12 0x00000000008d27df in handler::ha_write_row (this=0x7fadc4c57088, buf=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:5881
#13 0x000000000065f22b in write_record (thd=0x7fadcdfd7070, table=0x7fadc4c98e70, info=0x7fadee929eb0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:1882
#14 0x000000000065cc6a in mysql_insert (thd=0x7fadcdfd7070, table_list=0x7fadc4c22180, fields=..., values_list=..., update_fields=..., update_values=..., duplic=DUP_ERROR, ignore=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:991
#15 0x0000000000681e7a in mysql_execute_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:3894
#16 0x000000000068d168 in mysql_parse (thd=0x7fadcdfd7070, rawbuf=0x7fadc4c22088 "INSERT INTO t (a, b) VALUES (1, 0)", length=34, parser_state=0x7fadee92afa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#17 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fadcdfd7070, packet=0x7fadcdfdd071 "INSERT INTO t (a, b) VALUES (1, 0)", packet_length=34) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#18 0x000000000067a341 in do_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#19 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#20 0x00000000007b898c in handle_one_connection (arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#21 0x00007faded1a76fa in start_thread (arg=0x7fadee92c700) at pthread_create.c:333
#22 0x00007fadec854b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

```
#0  mtr_commit (mtr=0x7fadee929060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/mtr/mtr0mtr.cc:315
#1  0x0000000000b8bd93 in row_ins_clust_index_entry_low (flags=0, mode=2, index=0x7fadc9c4cc78, n_uniq=1, entry=0x7fadc4cbb378, n_ext=0, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:2613
#2  0x0000000000b8ccbe in row_ins_clust_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8, n_ext=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3001
#3  0x0000000000b8cfce in row_ins_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3099
#4  0x0000000000b8d292 in row_ins_index_entry_step (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3176
#5  0x0000000000b8d5b4 in row_ins (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3316
#6  0x0000000000b8d90e in row_ins_step (thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3441
#7  0x0000000000ba687c in row_insert_for_mysql (mysql_rec=0x7fadebc2b088 "\377\001", prebuilt=0x7fadc4cdd078) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0mysql.cc:1375
#8  0x0000000000a916bb in ha_innobase::write_row (this=0x7fadc4c57088, record=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:8720
#9  0x00000000008d27df in handler::ha_write_row (this=0x7fadc4c57088, buf=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:5881
#10 0x000000000065f22b in write_record (thd=0x7fadcdfd7070, table=0x7fadc4c98e70, info=0x7fadee929eb0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:1882
#11 0x000000000065cc6a in mysql_insert (thd=0x7fadcdfd7070, table_list=0x7fadc4c22180, fields=..., values_list=..., update_fields=..., update_values=..., duplic=DUP_ERROR, ignore=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:991
#12 0x0000000000681e7a in mysql_execute_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:3894
#13 0x000000000068d168 in mysql_parse (thd=0x7fadcdfd7070, rawbuf=0x7fadc4c22088 "INSERT INTO t (a, b) VALUES (1, 0)", length=34, parser_state=0x7fadee92afa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#14 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fadcdfd7070, packet=0x7fadcdfdd071 "INSERT INTO t (a, b) VALUES (1, 0)", packet_length=34) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#15 0x000000000067a341 in do_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#16 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#17 0x00000000007b898c in handle_one_connection (arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#18 0x00007faded1a76fa in start_thread (arg=0x7fadee92c700) at pthread_create.c:333
#19 0x00007fadec854b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

#### REDO record on INSERT
```
#0  mtr_commit (mtr=0x7fadee929060) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/mtr/mtr0mtr.cc:315
#1  0x0000000000b8bd93 in row_ins_clust_index_entry_low (flags=0, mode=2, index=0x7fadc9c4cc78, n_uniq=1, entry=0x7fadc4cbb378, n_ext=0, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:2613
#2  0x0000000000b8ccbe in row_ins_clust_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8, n_ext=0) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3001
#3  0x0000000000b8cfce in row_ins_index_entry (index=0x7fadc9c4cc78, entry=0x7fadc4cbb378, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3099
#4  0x0000000000b8d292 in row_ins_index_entry_step (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3176
#5  0x0000000000b8d5b4 in row_ins (node=0x7fadc4cdd568, thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3316
#6  0x0000000000b8d90e in row_ins_step (thr=0x7fadc4cdd7a8) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0ins.cc:3441
#7  0x0000000000ba687c in row_insert_for_mysql (mysql_rec=0x7fadebc2b088 "\377\001", prebuilt=0x7fadc4cdd078) at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/row/row0mysql.cc:1375
#8  0x0000000000a916bb in ha_innobase::write_row (this=0x7fadc4c57088, record=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/storage/xtradb/handler/ha_innodb.cc:8720
#9  0x00000000008d27df in handler::ha_write_row (this=0x7fadc4c57088, buf=0x7fadebc2b088 "\377\001") at /home/midenok/src/mariadb/mariadb_10.2/sql/handler.cc:5881
#10 0x000000000065f22b in write_record (thd=0x7fadcdfd7070, table=0x7fadc4c98e70, info=0x7fadee929eb0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:1882
#11 0x000000000065cc6a in mysql_insert (thd=0x7fadcdfd7070, table_list=0x7fadc4c22180, fields=..., values_list=..., update_fields=..., update_values=..., duplic=DUP_ERROR, ignore=false) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_insert.cc:991
#12 0x0000000000681e7a in mysql_execute_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:3894
#13 0x000000000068d168 in mysql_parse (thd=0x7fadcdfd7070, rawbuf=0x7fadc4c22088 "INSERT INTO t (a, b) VALUES (1, 0)", length=34, parser_state=0x7fadee92afa0) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:7314
#14 0x000000000067b634 in dispatch_command (command=COM_QUERY, thd=0x7fadcdfd7070, packet=0x7fadcdfdd071 "INSERT INTO t (a, b) VALUES (1, 0)", packet_length=34) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1486
#15 0x000000000067a341 in do_command (thd=0x7fadcdfd7070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_parse.cc:1107
#16 0x00000000007b8c4c in do_handle_one_connection (thd_arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1350
#17 0x00000000007b898c in handle_one_connection (arg=0x7fadcdf8f070) at /home/midenok/src/mariadb/mariadb_10.2/sql/sql_connect.cc:1262
#18 0x00007faded1a76fa in start_thread (arg=0x7fadee92c700) at pthread_create.c:333
#19 0x00007fadec854b5d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
```

## Code notes
### Functions
#### trx_undo_report_row_operation
> Writes information to an undo log about an insert, update, or a delete marking
> of a clustered index record. This information is used in a rollback of the
> transaction and in consistent reads that must look to the history of this
> transaction.
> @return	DB_SUCCESS or error code */

* Increases `trx->undo_no`

#### trx_undo_assign_undo
> Assigns an undo log for a transaction. A new undo log is created or a cached
> undo log reused.
> @return DB_SUCCESS if undo log assign successful, possible error codes
> are: DB_TOO_MANY_CONCURRENT_TRXS DB_OUT_OF_FILE_SPACE DB_READ_ONLY
> DB_OUT_OF_MEMORY */

* Called from `trx_undo_report_row_operation`

#### trx_assign_rseg
> Assign a read-only transaction a rollback-segment, if it is attempting
> to write to a TEMPORARY table. */

* assigns `trx->rseg` via trx_assign_rseg_low (in round-robin fashion)

#### trx_assign_rseg_low
> Assigns a rollback segment to a transaction in a round-robin fashion.
> @return	assigned rollback segment instance */

```
	do {
		rseg = trx_sys->rseg_array[i];
		ut_a(rseg == NULL || i == rseg->id);

		i = (rseg == NULL) ? 0 : i + 1;

	} while (rseg == NULL
		 || (rseg->space == 0
		     && n_tablespaces > 0
		     && trx_sys->rseg_array[1] != NULL));
```

What if all rollback segments are full (rseg->space == 0)? Do we get endless loop here?

#### trx_start_low
> Starts a transaction. */

* assigns `trx->rseg` for non-readonly transactions (via trx_assign_rseg_low)

#### trx_commit_in_memory
> Commits a transaction in memory. */

* clears `trx->rseg`


#### trx_undo_get_undo_rec_low
> Copies an undo record to heap. This function can be called if we know that
the undo log record exists.
@return	own: copy of the record */

Undo record comes from rollback pointer of record.

#### row_search_for_mysql
> Searches for rows in the database. This is used in the interface to
MySQL. This function opens a cursor, and also implements fetch next
and fetch prev. NOTE that if we do a search with a full key value
from a unique index (ROW_SEL_EXACT), then we will not store the cursor
position and fetch next or fetch prev must not be tried to the cursor!
@return DB_SUCCESS, DB_RECORD_NOT_FOUND, DB_END_OF_INDEX, DB_DEADLOCK,
DB_LOCK_TABLE_FULL, DB_CORRUPTION, DB_SEARCH_ABORTED_BY_USER or
DB_TOO_BIG_RECORD */

Does actual job for SELECT.

#### srv_wake_purge_thread_if_not_active
> Tells the purge thread that there has been activity in the database
and wakes up the purge thread if it is suspended (not sleeping).  Note
that there is a small chance that the purge thread stays suspended
(we do not protect our check with the srv_sys_t:mutex and the
purge_sys->latch, for performance reasons). */

### Objects
#### trx_sys (global object)
> The transaction system

```
	trx_rseg_t*	const rseg_array[TRX_SYS_N_RSEGS];
					/*!< Pointer array to rollback
					segments; NULL if slot not in use;
					created and destroyed in
					single-threaded mode; not protected
					by any mutex, because it is read-only
					during multi-threaded operation */
```

## Thoughts
### On creation of Consistent Read View
As described in [Performance Problem in MySQL 5.5](https://blogs.oracle.com/mysqlinnodb/entry/repeatable_read_isolation_level_in) creation of Consistent Read View requires remembering the active transaction list (`read_view_t::trx_ids`, though only RW transactions counted since 5.6), so it would be possible to step back past the any of these transactions. This approach is not very effective. Better approach would be to assign a stamp of transaction end (equal to a total number of complete transactions). This stamp is not known until the transaction completes, so at first glance this seems to not be possible.

### On creation of redundant undo versions
There is no need to accumulate undo history in scope of single transaction, because nothing needs to see inside the middle of current transaction:

1. Consistent Read View should see latest modifications inside the current transaction as well as it should see the view's starting point outside of current transaction;
2. This applies to dirty reads (READ UNCOMMITTED) as well with the only difference that they should see last modifications of all transactions, i.e. the clustered tree as is.
3. 

When repeated update occurs on same record within the scope of single transaction, it should merge the update with previous corresponding undo record, not to add a new one. Thus, we will get one undo record per row per transaction.

## Links
### Refman
* [Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/5.7/en/innodb-index-types.html)
* [InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/5.7/en/innodb-multi-versioning.html)
* [Physical Structure of an InnoDB Index](http://dev.mysql.com/doc/refman/5.7/en/innodb-physical-structure.html)
* [InnoDB Purge Scheduling](https://dev.mysql.com/doc/refman/5.6/en/innodb-improved-purge-scheduling.html)

### [Transactions on InnoDB](https://blogs.oracle.com/mysqlinnodb/)
* [Data Organization in InnoDB](https://blogs.oracle.com/mysqlinnodb/entry/data_organization_in_innodb)
* [Redo Logging in InnoDB](https://blogs.oracle.com/mysqlinnodb/entry/redo_logging_in_innodb)
* [InnoDB Redundant Row Format](https://blogs.oracle.com/mysqlinnodb/entry/innodb_redundant_row_format)
* [Repeatable Read Isolation Level in InnoDB - How Consistent Read View Works](https://blogs.oracle.com/mysqlinnodb/entry/repeatable_read_isolation_level_in)

### More
* [How InnoDB performs a checkpoint](http://www.xaprb.com/blog/2011/01/29/how-innodb-performs-a-checkpoint/)
* [How InnoDB handles REDO logging](https://www.percona.com/blog/2011/02/03/how-innodb-handles-redo-logging/)