export ORACLE_SID=$ORACLE_SID
export ORAENV_ASK=YES
ensure audit directory is present: $ORACLE_BASE/admin/$ORACLE_SID/adump
ensure that LISTENER_$ORACLE_SID is available in the $ORACLE_HOME/network/admin/tnsnames.ora file

start rman

rman target /
startup nomount
restore spfile from '/home/oracle/db_backup/$ORACLE_SID/spfile_$ORACLE_SID_20160811_33rcv8hm_1_1';
shutdown immediate;



startup nomount;

restore controlfile from '/home/oracle/db_backup/$ORACLE_SID/$ORACLE_SID.ctl';

alter database mount;

list backup of archivelog all

{ if latest Next SCN on list = 790043414 then restore and recover until 790043414 -1 = 790043413 }

restore database until scn 790043413;
recover database until scn 790043413;


alter database open resetlogs;


select name,open_mode,log_mode from v$database;
select name,open_mode from v$pdbs;

exit

srvctl add database -d $ORACLE_SID -o $ORACLE_HOME
srvctl start database -d $ORACLE_SID