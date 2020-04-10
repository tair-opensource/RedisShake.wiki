If you have a question that isn't listed below, please create an issue and we will do response and then add in this document if necessary.

### Q: Does RedisShake support from v2.8 to v4.0?
**A**: Yes, almost all synchronizations that from low version to high version are supported. E.g., 2.8 to 4.0, 4.0 to 5.0, 2.8 to 2.8.

### Q: Does RedisShake support from standalone to cluster?
**A**: Yes, the source side can be `standalone`, `cluster` while the target side can be `standalone`, `cluster`, `proxy`. 

### Q: How to solve the "decode Redis resp failed. [error]: EOF" error?
**A**: If the source side is a slave, and the connection between master and slave is broken, then slave Redis will shut down the redis-shake fetching connection.

### Q: How to solve the "[PANIC] read sync response = ''. EOF" error?
**A**: Users should check the source Redis log. Generally speaking, the source Redis is saving RDB and reject the new connection, so users can wait for serval minutes and retry.

### Q: How to solve the "-ERR Can't SYNC while not connected with my master" error?
**A**: See the above question.

### Q: How to solve the "target key name is busy" error?
**A**: This means the target Redis already has the key that sent from the source. There're three ways to solve this problem: 

1. Delete this key on the target side.
2. Enable "rewrite=true" in the configuration. (since v1.6.27, set `key_exists = rewrite`)
3. Set "key_exists = ignore" to ignore this conflict key.

### Q: How to solve the "-ERR Unable to perform background save" error?
**A**: It means the source Redis runs out of memory so `bgsave` command failed.

### Q: How to solve the "OOM command not allowed when used memory > 'maxmemory'" error?
**A**: It means the target Redis memory is too small to write the data, please increase the memory.

### Q: How to solve the "[PANIC] parse rdb entry error, if the err is :EOF, please check that if the src db log has client outout buffer oom, if so set output buffer larger." error?
**A**: It means the output buffer is out of memory. This case happens when RDB is too bigger or writing speed is too fast so that redis-shake can't pull data in time. So here comes our recommendation:<br>

1. increase the `parallel` parameter in the configuration(`redis-shake.conf`).
2. increase the `output-buffer-limit` parameter in the source Redis configuration.
3. restart redis-shake at low network/business flow period.

### Q: Does redis-shake support breakpoint resume?
**A**: Current, no, we consider to support this function may be on the next version.

### Q: How to solve the "restore command error key:xxx err:-ERR server closed connection" error?
**A**: The error is raised in the target redis. It's most likely that the key is too big so that using `restore` command in RDB syncing failed. Please reduce the value of the `big_key_threshold` parameter in configuration, once the length of key overpass this threshold, all the fields will be split and write into the target in order.

### Q: How to solve the "[PANIC] auth failed[-ERR unknown command '']" error?
**A**: Set the `source.auth_type = auth` and `target.auth_type = auth`, this problem has been solved since v2.6.26. see https://github.com/alibaba/RedisShake/issues/237

### Q: How to solve the "ERR redis tempory failure" error?
**A**: This usually happens when the target redis is cluster and db node has experienced master-slave role switched so that the connection needs rebuild. Please check the redis log to confirm that. Clean the target data and try to restart RedisShake.

### Q: How to solve the "Error: NOSCRIPT No matching script. Please use EVAL" error?
**A**: This error means the Lua script lost in the target Redis. In Redis version v4.0.4, the RDB file includes Lua script so this error won't raise. When Redis version is less than v4.0.4, the `evalsha` command will convert to `eval` command which will carry the Lua script the first time tunnel build, after that, `evalsha` won't convert to `eval`. So when redis-shake connects slave which under v4.0.4, run `evalsha` on the source Redis will raise this error. There're several methods to solve this problem:<br>

* Upgrading source Redis version bigger than or equal to v4.0.4.
* Redis-shake connects the master instead of the slave on the source Redis.
* Adding Lua script into the target Redis manually.
* Enabling `redis.replicate_commands()` in the Lua script so only transaction(`multi`+xxxx+`exec`) but not the Lua script will be synced.

### Q: How to sync Redis when `sync` and `psync` commands don't support?
**A**: In v1.4 version, we support `rump` mode just like [rump](https://github.com/stickermule/rump) to do full synchronization by `scan` command. However, incremental synchronization is not supported like `sync` and `psync`. Plus, we support to fetch data from Alibaba cloud cluster Redis and Tencent cloud cluster Redis although these `scan` commands are different from the open source `scan` command.

### Q: How to solve "checksum validation failed" error?
**A**: It is because of the source Redis disable checksum, you can set `config set rdbchecksum yes` to enable it.

### Q: How to solve "ERR 'EVAL' command keys must in the same slot" error?
**A**: It means the keys manipulated in the Lua script are not exist on the same DB. So users should modify the Lua script, or add the hashtag to make the keys go into the same DB. In the coming version, redis-shake will support filter commands so Lua can't pass.

### Q: How to solve the "Conf.Options check failed: get target redis version failed[EOF]" error?
**A**: Some redis type like `twemproxy` may not support `info server` command to fetch redis version, so users can set `target.version` in the configuration to add it manually.

### Q: How to solve the "ERR syntax error" error?
**A**: This error usually raised when the target redis version is less than source redis version so that some commands format are not compatible.

### Q: How to solve the "[xxx] redis address should be all masters or all slaves, master:[xxx], slave[xxx]" error?
**A**: This error means if the redis address is cluster, users should input either master role or slave role, not both. see [issue#149](https://github.com/alibaba/RedisShake/issues/149)

### Q: Does redis-shake supports syncing different DB(0-15) on the source side to the cluster?
**A**: Because of Redis cluster only supports db0, so redis-shake will only syncing DB0 to the cluster.

### Q: Does redis-shake supports filtering Lua script(not pass)?
**A**: Yes, redis-shake adds `filter.lua` to filter Lua since v1.6.9. However, in redis 5.0, the Lua script converts to a transaction(`multi`+`{commands}`+`exec`) which will be passed.

### Q: How to solve "do dump with failed[EOF]" error?
**A**: It means the source Redis disconnected, users should check the log. Generally speaking, it's because of the key is too big and the output buffer is full, so increasing the output buffer on the source or decrease the `big_key_threshold` parameter in the configuration are two solutions.

### Q: How to solve "ECONNTIMEOUT" error?
**A**: All the DB nodes on the target cluster side should be network reachable.

### Q: How to solve "Error: CROSSSLOT Keys in request don't hash to the same slot" error?
**A**: This means the keys migrated from the source not distribute on the same slot on the target. This error can easily occur when executing a Lua script or operating multiple key commands, especially when the source Redis is standalone while the target is Redis cluster. Users can enable debug log(`log.level = debug`) to find which command or Lua script is illegal and then solve the problem manually.

### Q: How to solve "ERR DUMP payload version or checksum are wrong"?
**A**: This error occurs when running rump mode from big version to small version, e.g., 4.0 to 2.8, 5.0 to 4.0. This is because some data structure has been changed in the new version. Users can set `big_key_threshold` to 1 so that every key will be split to solve this problem.

### Q: How to solve "[PANIC] restore command response = 'ECONNTIMEOUT: dial tcp xxx:1000: connect: cannot assign requested address', should be 'OK'" error?
**A**: Generally speaking, it means the socket port of redis-shake host runs out.

### Q: How to solve "ERR syntax error"?
**A**: When source redis or input RDB version is 5.0 while the target is less than 5.0, e.g., 2.8, 4.0, the `restore` command has already been modified so this error will happen. In the current newest version(1.6.24), this problem hasn't been solved. We'll solve it in the next version, maybe 1.6.25, 1.8, or 2.0.

### Q: How to solve "run ChooseNodeWithCmd failed[transaction command[xxxx] key[yyyyy] not hashed in the same slot]"?
**A**: In redis cluster, all the keys in a transaction must run in the same slot. This error usually happens when the source redis is standalone while the target is a cluster.

### Q: What does "return error[ERR Bad data format], ignore it and try to split the value" means?
**A**: It means the source rdb version is bigger than the target, so use "restore" command to restore the key failed. Don't worry about this error because redis-shake will split the key into small piece, e.g., `list` will be translated to `lpush` command. However, the performance will be decreased, it's better to set `big_key_threshold` to 1 and then restart.

### Q: How to check if the migration is finished?
**A**: After the full synchronization is completed, redis-shake will perform real-time incremental synchronization. The user can determine whether the synchronization is completed by comparing whether `PullCommandTotal - BypassCommandTotal == PushCommandTotal` of the metric interface.

* PullCommandTotal: commands pull from the source Redis.
* BypassCommandTotal: commands filtered. In redis-shake, some commands will be filtered like "opinfo", and if the filter given in the configuration.
* PushCommandTotal: commands push to the target Redis.

### Q: If I both set `target.db = 3` and `filter.db.whitelist = 0;5;10`, what will happen?
**A**: The db from 0, 5 and 10 on the source Redis will set into db 3 on the target. If the target Redis type is a cluster, `target.db` should only be 0 or -1, 0 means all data will set into db0, -1 means disable so that only db0 on the source will set into db0 on the target.

### Q: Does RedisShake supports Codis and twemproxy?
**A**: Yes. If the source Redis type is codis or twemproxy, please fetch data from DB node. If the target Redis type is codis or twemproxy, please set the `big_key_threshold` to 1 so that all `restore` command will be parse to Redis command like `set`, `hset`, `zset`, `rpush` and so on, the reason to do so is because Codis and twemproxy disable `restore` command. Plus, `filter.lua` should enable because Codis and twemproxy disable write lua script.

### Q: When I set type "restore", why doesn't RedisShake exit when finish restoring RDB but print "wait forever"?
**A**: This setting is used for the external management program to catch the status. Users can set `http_profile = -1` so that RedisShake will exit when finish restoring RDB.

### Q: If I set `source.rdb.parallel = 4`, but I have 8 db, how many `dbSyncer` will be started?
**A**: `source.rdb.parallel` means the RDB syncing concurrence. At first, only 4 `dbSyncer`/`dbRestore`s start, if one `dbSyncer` finish syncing RDB which means complete full sync and enter the increment syncing stage, the fifth `dbSyncer` starts. If another `dbSyncer` complete full sync again, the sixth `dbSyncer` starts. So when all `dbSyncer` complete full sync, there will be 8 `dbSyncer`s at last.