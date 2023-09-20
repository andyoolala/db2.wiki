## Prework

1. Create the same Db2 instance
2. Filesystem must consistent in original
3. Making fully backups and related arclog files in place

## Create Database

```bash
$ su - ${db2inst}
$ db2set DB2COMM=TCPIP
$ db2set DB2CODEPAGE=950
$ db2 update dbm cfg using SVCENAME DB2_${db2inst}
$ db2start
$ db2 "CREATE DATABASE ${DB_NAME} ON '/${db2inst}/${DB_NAME}' USING CODESET BIG5 TERRITORY TW"
```
### Restore Database 

1. Restore Database
```bash
$ db2 "restore database ${DB_NAME} from '/backup_dir/'"
DB20000I  The RESTORE DATABASE command completed successfully.
```
2. Get arclog files which is needed for rollforward
```bash
$ db2 rollforward database ${DB_NAME} query status using local time

                                 Rollforward Status

 Input database alias                   = ${DB_NAME}
 Number of nodes have returned status   = 1

 Node number                            = 0
 Rollforward status                     = DB  working
 Next log file to be read               = S0016545.LOG
 Log files processed                    = S0016541.LOG - S0016544.LOG
 Last committed transaction             = 2023-09-12-21.04.09.000000 Local
```

3. Copy arclog files to arclog path
```bash
$ db2 get db cfg for  ${DB_NAME}  |grep 'LOGARCHMETH1'
 First log archive method                 (LOGARCHMETH1) = DISK:/${db2inst}/${DB_NAME}/arclog/

sudo cp /path_of_arclog_backup/S001654* /${db2inst}/${DB_NAME}/arclog/${db2inst}/${DB_NAME}/NODE0000/C0000004/
```

4. Applying rollforward
```bash
$ db2 rollforward db ${DB_NAME} to end of logs
                                 Rollforward Status

 Input database alias                   = ${DB_NAME}
 Number of nodes have returned status   = 1

 Node number                            = 0
 Rollforward status                     = DB  working
 Next log file to be read               = S0016545.LOG
 Log files processed                    = S0016541.LOG - S0016545.LOG
 Last committed transaction             = 2023-09-12-21.04.09.000000 Local

DB20000I  The ROLLFORWARD command completed successfully.
$ db2 rollforward db ${DB_NAME} stop

                                 Rollforward Status

 Input database alias                   = ${DB_NAME}
 Number of nodes have returned status   = 1

 Node number                            = 0
 Rollforward status                     = not pending
 Next log file to be read               =
 Log files processed                    = S0016541.LOG - S0016545.LOG
 Last committed transaction             = 2023-09-12-21.04.09.000000 Local

DB20000I  The ROLLFORWARD command completed successfully.
```

5. Verify database is accessible

