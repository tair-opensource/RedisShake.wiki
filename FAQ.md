If you have a question that isn't listed below, please create an issue and we will do response and then add in this document if necessary.

### Q: How to solve the "decode Redis resp failed. [error]: EOF" error?
**A**: If the source side is a slave, and the connection between master and slave is broken, then slave Redis will shut down the redis-shake fetching connection.

### Q: How to solve the "-ERR Can't SYNC while not connected with my master" error?
**A**: See the above question.

### Q: How to solve the "-ERR Unable to perform background save" error?
**A**: It means the source Redis runs out of memory so `bgsave` command failed.

### Q: How to solve the "[PANIC] parse rdb entry error, if the err is :EOF, please check that if the src db log has client outout buffer oom, if so set output buffer larger." error?
**A**: It means the output buffer is out of memory. This case happens when RDB is too bigger or writing speed is too fast so that redis-shake can't pull data in time. So here comes our recommendation:<br>

1. increase the `parallel` parameter in the configuration(`redis-shake.conf`).
2. increase the `output-buffer-limit` parameter in the source Redis configuration.

### Q: Does redis-shake support breakpoint resume?
**A**: Current, no, we consider to support this function may be on the next version.

### Q: How to solve the "restore command error key:xxx err:-ERR server closed connection" error?
**A**: The error is raised in the target redis. It's most likely that the key is too big so that using `restore` command in RDB syncing failed. Please reduce the value of the `big_key_threshold` parameter in configuration, once the length of key overpass this threshold, all the fields will be split and write into the target in order.

### Q: How to solve the "Error: NOSCRIPT No matching script. Please use EVAL" error?
**A**: This error means the Lua script lost in the target redis. Please check out this [issue](https://github.com/alibaba/RedisShake/issues/36) to see more details.