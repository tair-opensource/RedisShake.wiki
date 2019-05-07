This is a tutorial about how to set up. You can also check out this [Chinese tutorial](https://github.com/alibaba/RedisShake/wiki/%E7%AC%AC%E4%B8%80%E6%AC%A1%E4%BD%BF%E7%94%A8%EF%BC%8C%E5%A6%82%E4%BD%95%E8%BF%9B%E8%A1%8C%E9%85%8D%E7%BD%AE%EF%BC%9F).

We highly suggest to read wiki faq first if you meet some problems in usage. If this document can't solve your problem, please add into the issue.

The usage including the following 4 steps:

* download code
* compile code or use binary in bin.
* modify the configuration.
* run

## 1. download code
&emsp;&emsp; Using git clone to clone the code or download the tar/zip package directly.

## 2. compile code
&emsp;&emsp; Users can compile in the way described in the [README's Usage](https://github.com/alibaba/RedisShake#usage), but since the dependent libraries need to be downloaded. So you need to download [govendor](https://github.com/kardianos/govendor):`go get -u github.com/kardianos/govendor` first, then use govendor to download the dependencies (govendor sync command). Note: GOPATH needs to be configured when downloading dependencies. After downloading, you can directly call the build.sh script to compile and execute.<br>
&emsp;&emsp; Users can also use the `redis-shake` binary file in the bin directory to run directly, but usually, the update of the binary file will lag behind the code update. You can print the version number `-version` to check this. We recommend using a compiled way to run.<br>

## 3. modify the configuration
&emsp;&emsp; This part should be the most confusing place for users. In order to meet the flexible configuration for users, more configuration items are currently open, but users do not need to manage so many items at first. Most users use `sync` mode, so there are only 4 fields should be set:

1. `source.address`: the source redis address. Redis-shake supports syncing data from cluster since v1.6, if so, split the DB by semicolon(;).
2. `source.password_raw`: the source redis password.
3. `target.address`: the target redis address. Redis-shake supports syncing data to cluster since v1.6, if so, split the DB by semicolon(;).
4. `target.password_raw`: the target redis password.

Users can then run the binary directly: `./redis-shake -conf=../conf/redis-shake.conf -type=sync`.

### 3.1 How to use `dump` mode?
&emsp;&emsp; The `source.address` and `source.password_raw` should be set, after that, the `output_rdb` marks the output rdb filename.

### 3.2 How to use `decode` mode?
&emsp;&emsp; Set `input_rdb ` and `output_rdb`. Redis-shake read the `input_rdb` and write the decoded json result into `output_rdb`.

### 3.3 How to use `restore` mode?
&emsp;&emsp; Set `input_rdb` marks the input rdb files, then set `target.address` and `target.password_raw`.

### 3.4 How to use `rump` mode?
&emsp;&emsp; First, configure the source redis and the destination redis address and password. If the source is Alibaba Cloud or Tencent Cloud's cluster redis version, configure `scan.special_cloud` to `aliyun_cluster` or `tencent_cluster`, redis-shake will scan the key from the source and then write into the target. <br>
&emsp;&emsp; If the source redis does not support the `scan` command, you can also specify `scan.key_file` to mark the fetching key list. Redis-shake will `dump` and `restore` the data according to this file. <br>

### 3.5 How to improve the full sync performance?
&emsp;&emsp; Increase the `parallel`.

### 3.6 Does redis-shake support filter?
&emsp;&emsp; Yes. Users can set `filter.db`, `filter.key` and `filter.slot` to filter data.

## 4. run
&emsp;&emsp; run `./redis-shake -conf=../conf/redis-shake.conf -type=xxx`.