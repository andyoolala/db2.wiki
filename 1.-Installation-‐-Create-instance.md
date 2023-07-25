## Create instance user and group

```sh
$ /usr/sbin/groupadd db2adm
$ useradd -g db2adm -c "DB2 Instance" -d /${home_dir} ${instance_username}
```

## Setup dedicated lv for instance directory (option)

```sh
$ mv /${home_dir} /${home_dir}_tmp
$ mkfs.xfs /dev/${volumn_group}/${home_dir}_home
$ mkdir /${home_dir}
$ mount /dev/${volumn_group}/${home_dir}_home /${home_dir}
$ cp -a /${home_dir}_tmp/.[^.]* /${home_dir}
$ chown -R ${home_dir}:db2adm /${home_dir}
$ chmod -R 0755 /${home_dir}
```

## Create db2 instance

```sh
$ cd  /opt/ibm/db2/V11.1/instance
$ ./db2icrt -s ese -u $istance_owner_uid $istance_owner_gid
```
> db2icrt will create instance on owner's home directory

## Config instance

```sh
$ su - ${instance_username}
```

setup instance connection protocol

```sh
$ db2set DB2COMM=TCPIP
```

setup character set 

```sh
$ db2set DB2CODEPAGE=950
```

query instance config (database manager)

```sh
$ db2 get dbm cfg
```

setup service name

```sh
$ db2 update dbm cfg using SVCENAME ${service_name}
```

> After the instance created , a group of ${service_name} are defined in /etc/services 

