```
vi /etc/rsyslog.conf
# Save db2audit log to db2audit
user.*                                                  /var/log/db2audit

or

vi /etc/rsyslog.d/2-db2audit.conf
# Save db2audit log to db2audit
if $programname == 'db2audit' then {
    action(type="omfile" file="/var/log/db2audit")
    stop
}



vi /etc/logrotate.d/db2audit
/var/log/db2audit
{
    missingok
    sharedscripts
    compress
    dateext
    rotate 4
    size 100M
    copytruncate
}


systemctl restart rsyslog

db2audit extract syslog user.info from files ${audit_archive_path}/*
```                                                                                                      