## setup hadr database

1.  Create Database & bufferpools ( standby )

```
db2 "create db ${DB_NAME} on ... "

db2 "update db cfg for ${DB_NAME} using LOGFILSIZ 12800"
db2 "update db cfg for ${DB_NAME} using LOGPRIMARY 10"
db2 "update db cfg for ${DB_NAME} using LOGSECOND 20"
db2 "update db cfg for ${DB_NAME} using NEWLOGPATH ... "
db2 "update db cfg for ${DB_NAME} using BLK_LOG_DSK_FUL YES"
db2 "CREATE BUFFERPOOL ${BP_NAME}  SIZE ... PAGESIZE ... "
```

2. Setup HADR ( primary )
```
db2 update db cfg for ${DB_NAME} using trackmod on
db2 update db cfg for ${DB_NAME} using logindexbuild on
db2 update db cfg for ${DB_NAME} using HADR_LOCAL_HOST ${LOCAL_HOST_IP} 
db2 update db cfg for ${DB_NAME} using HADR_LOCAL_SVC ${LOCAL_HOST_PORT} 
db2 update db cfg for ${DB_NAME} using HADR_REMOTE_HOST ${REMOTE_HOST_IP} 
db2 update db cfg for ${DB_NAME} using HADR_REMOTE_SVC ${REMOTE_HOST_PORT} 
db2 update db cfg for ${DB_NAME} using HADR_REMOTE_INST ${REMOTE_HOST_INST} 
db2 update db cfg for ${DB_NAME} using HADR_TIMEOUT 60
db2 update db cfg for ${DB_NAME} using HADR_PEER_WINDOW 0
db2 update db cfg for ${DB_NAME} using HADR_SYNCMODE NEARSYNC
```

3. restart db2 instance ( primary )
4. Setup HADR ( standby )
```
db2 update db cfg for ${DB_NAME} using trackmod on
db2 update db cfg for ${DB_NAME} using logindexbuild on
db2 update db cfg for ${DB_NAME} using HADR_LOCAL_HOST ${LOCAL_HOST_IP} 
db2 update db cfg for ${DB_NAME} using HADR_LOCAL_SVC ${LOCAL_HOST_PORT} 
db2 update db cfg for ${DB_NAME} using HADR_REMOTE_HOST ${REMOTE_HOST_IP} 
db2 update db cfg for ${DB_NAME} using HADR_REMOTE_SVC ${REMOTE_HOST_PORT} 
db2 update db cfg for ${DB_NAME} using HADR_REMOTE_INST ${REMOTE_HOST_INST} 
db2 update db cfg for ${DB_NAME} using HADR_TIMEOUT 60
db2 update db cfg for ${DB_NAME} using HADR_PEER_WINDOW 0
db2 update db cfg for ${DB_NAME} using HADR_SYNCMODE NEARSYNC
```
5. restore database ( standby )
```
db2 deactivate db ${DB_NAME}
db2 restore db ${DB_NAME} from ...
```

6. start hadr ( standby )
```
db2 start hadr on db ${DB_NAME} as standby
```

7. start hadr ( primary )
```
db2 start hadr on db ${DB_NAME} as primary
```

8. hadr status
```
db2pd -d ${DB_NAME} -hadr
```

## Rebuild standby database

repeat [step 5 ~ 6](#setup-hadr-database)

## trouble shooting

### CASE 1 : HADR_STATE =  REMOTE CATCHUP PENDING

1. check standby archive log file
```
db2pd -d CENTDB -hadr |grep STANDBY_LOG_FILE
```
2. check archive log path
```
db2 get db cfg for centdb |grep -i LOGARCHMETH
```
3. verify archive log file gap between primary & standby node , make the files in place


