This is a tutorial about how to set up. You can also check out this [Chinese tutorial](https://github.com/alibaba/RedisShake/wiki/%E7%AC%AC%E4%B8%80%E6%AC%A1%E4%BD%BF%E7%94%A8%EF%BC%8C%E5%A6%82%E4%BD%95%E8%BF%9B%E8%A1%8C%E9%85%8D%E7%BD%AE%EF%BC%9F).

We highly suggest to read wiki faq first if you meet some problems in usage. If this document can't solve your problem, please add into the issue.

The usage including the following 4 steps:

* download code
* compile code or use binary in bin.
* modify the configuration.
* run

## 1. download code
&emsp;&emsp; Using git clone to clone the code or [download](https://github.com/alibaba/RedisShake/releases) the tar/zip package directly.

## 2. compile code
&emsp;&emsp; Users can compile in the way described in the [README's Usage](https://github.com/alibaba/RedisShake#usage), but since the dependent libraries need to be downloaded. So you need to download [govendor](https://github.com/kardianos/govendor):`go get -u github.com/kardianos/govendor` first, then use govendor to download the dependencies (govendor sync command). Note: GOPATH needs to be configured when downloading dependencies. After downloading, you can directly call the build.sh script to compile and execute.<br>
&emsp;&emsp; Users can also use the `redis-shake` binary file in the bin directory to run directly, but usually, the update of the binary file will lag behind the code update. You can print the version number `-version` to check this. We recommend using a compiled way to run.<br>

## 3. modify the configuration
&emsp;&emsp; This part should be the most confusing place for users. In order to meet the flexible configuration for users, more configuration items are currently open, but users do not need to manage so many items at first. Most users use `sync` mode, so there are only 6 fields should be set:

1. `source.type`: the source redis type that includes the following 4 types. 

* `standalone`: standalone redis mode.
* `sentinel`: sentinel mode.
* `cluster`: cluster mode.
* `proxy`: proxy mode.

2. `source.address`: the source redis address. Redis-shake supports syncing data from cluster since v1.6. Different `source.address` matches different `source.type`:

* `standalone`: the input address should be single DB node.
* `sentinel`: the address should be `sentinel_master_name:master_or_slave@sentinel_cluster_address`. `sentinel_master_name` marks the sentinel master name; `master_or_slave` means `master` or `slave` role of redis you wanted to fetch; `sentinel_cluster_address` marks the sentinel cluster address.
* `cluster `: the cluster address split by semicolon(";"). If there has a '@' before cluster address, redis-shake will automatically detect the cluster address by `cluster nodes` command so you can configure only 1 node in the cluster address. 
* `proxy`: set single proxy address. This is only used in `rump` mode.

3. `source.password_raw`: the source redis password.
4. `target.type`: the target redis type that also includes the following 4 types. 

* `standalone`: standalone redis mode.
* `sentinel`: sentinel mode.
* `cluster`: cluster mode.
* `proxy`: proxy mode.

5. `target.address`: the target redis address. Redis-shake supports syncing data from cluster since v1.6. Different `target.address` matches different `target.type`:
* `standalone`: see `source.address`.
* `sentinel`: see `source.address`.
* `cluster `: see `source.address`.
* `proxy`: set one or several proxies address. The data will be written into different proxy by round-robin method while 1 DB on the source side only match 1 DB on the target.

6. `target.password_raw`: the target redis password.

Users can then run the binary directly: `./redis-shake -conf=../conf/redis-shake.conf -type=sync`.

### 3.1 Example: standalone to standalone sync.
* `source.type`: standalone
* `source.address`: 10.1.1.1:20441
* `source.password`: 12345
* `target.type`: standalone
* `target.address`: 10.1.1.1:20551
* `target.password`: 12345

### 3.2 Example: cluster to cluster sync.
* `source.type`: cluster
* `source.address`: 10.1.1.1:20441;10.1.1.1:20443;10.1.1.1:20445
* `source.password`: 12345
* `target.type`: cluster
* `target.address`: 10.1.1.1:20551;10.1.1.1:20553;10.1.1.1:20555
* `target.password`: 12345

&emsp;&emsp;For `source.address` and `target.address`, users can set `@` before address to enable node automatic detection. Plus, if there is `master`(by default) or `slave` string before `@`, redis-shake builds connection from `master` or `slave` respectively:
* `source.type`: cluster
* `source.address`: master@10.1.1.1:20441
* `source.password`: 12345
* `target.type`: cluster
* `target.address`: @10.1.1.1:20551
* `target.password`: 12345

### 3.3 Example: cluster to proxy
* `source.type`: cluster
* `source.address`: 10.1.1.1:20441;10.1.1.1:20443;10.1.1.1:20445;10.1.1.1:20447
* `source.password`: 12345
* `target.type`: proxy
* `target.address`: 10.1.1.1:30331;10.1.1.1:30441;10.1.1.1:30551
* `target.password`: 12345

&emsp;&emsp;`source.address` also supports automatic detection，see[3.2](#32-example-cluster-to-cluster-sync)。For the target side, as we mentioned before, different data from DB on the source side will be written into different proxy:
* 10.1.1.1:20441, 10.1.1.1:20447 => 10.1.1.1:30331
* 10.1.1.1:20443 => 10.1.1.1:30441
* 10.1.1.1:20445 => 10.1.1.1:30551

### 3.4 How to use `dump` mode?
&emsp;&emsp; The `source.address` and `source.password_raw` should be set(see `source.*` in [3.2](#32-example-cluster-to-cluster-sync)), after that, the `output_rdb` marks the output rdb filename.

### 3.5 How to use `decode` mode?
&emsp;&emsp; Set `input_rdb ` and `output_rdb`. Redis-shake read the `input_rdb` and write the decoded json result into `output_rdb`.

### 3.6 How to use `restore` mode?
&emsp;&emsp; Set `input_rdb` marks the input rdb files, then set `target.address` and `target.password_raw`(see `target.*` in [3.2](#32-example-cluster-to-cluster-sync)).

### 3.7 How to use `rump` mode?
&emsp;&emsp; First, configure the source redis and the destination redis address and password. If the source is Alibaba Cloud or Tencent Cloud's cluster redis version, configure `scan.special_cloud` to `aliyun_cluster` or `tencent_cluster`, redis-shake will scan the key from the source and then write into the target. <br>
&emsp;&emsp; If the source redis does not support the `scan` command, you can also specify `scan.key_file` to mark the fetching key list. Redis-shake will `dump` and `restore` the data according to this file. <br>

### 3.8 How to improve the full sync performance?
&emsp;&emsp; Increase the `parallel`.

### 3.9 Does redis-shake support filter?
&emsp;&emsp; Yes. Users can set `filter.db`, `filter.key` and `filter.slot` to filter data.

### 3.10 How to enable TLS?
&emsp;&emsp; For some cloud vendors, TLS is supported so that users can enable `source.tls_enable` or `target.tls_enable`. Currently, this parameter is only used for `standalone` mode.

### 3.11 How to sync Codis?
&emsp;&emsp; Check out this [question](https://github.com/alibaba/RedisShake/wiki/FAQ#q-does-redisshake-supports-codis).

## 4. run
&emsp;&emsp; run `./redis-shake -conf=../conf/redis-shake.conf -type=xxx`.