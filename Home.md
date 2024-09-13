Welcome to the redis-shake wiki!

# redis-shake 4.x 系列文档（推荐）
⚠️ 请跳转：https://tair-opensource.github.io/RedisShake/

# redis-shake 3.x 系列文档（停止维护、答疑）

- redis-shake 支持三种数据迁移模式：`sync`、`restore` 和 `scan`：
    - [快速开始：数据迁移（使用 sync 模式）](https://github.com/alibaba/RedisShake/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B%EF%BC%9A%E6%95%B0%E6%8D%AE%E8%BF%81%E7%A7%BB)
    - [快速开始：从 dump.rdb 恢复数据（使用 restore 模式）](https://github.com/alibaba/RedisShake/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B%EF%BC%9A%E4%BB%8E-dump.rdb-%E6%81%A2%E5%A4%8D%E6%95%B0%E6%8D%AE)
    - [快速开始：数据迁移（使用 scan 模式）](https://github.com/alibaba/RedisShake/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B%EF%BC%9A%E6%95%B0%E6%8D%AE%E8%BF%81%E7%A7%BB%EF%BC%88%E4%BD%BF%E7%94%A8-scan-%E6%A8%A1%E5%BC%8F%EF%BC%89)
- [使用 filters 做数据清洗](https://github.com/alibaba/RedisShake/wiki/%E4%BD%BF%E7%94%A8-filters-%E5%81%9A%E6%95%B0%E6%8D%AE%E6%B8%85%E6%B4%97)
- [运行日志](https://github.com/alibaba/RedisShake/wiki/%E8%BF%90%E8%A1%8C%E6%97%A5%E5%BF%97)
- [运行监控](https://github.com/alibaba/RedisShake/wiki/%E8%BF%90%E8%A1%8C%E7%9B%91%E6%8E%A7)
- [从常见云厂商迁出数据](https://github.com/alibaba/RedisShake/wiki/%E4%BB%8E%E5%B8%B8%E8%A7%81%E4%BA%91%E5%8E%82%E5%95%86%E8%BF%81%E5%87%BA%E6%95%B0%E6%8D%AE)
- [常见报错](https://github.com/alibaba/RedisShake/wiki/%E5%B8%B8%E8%A7%81%E6%8A%A5%E9%94%99)

## 内存占用
redis-shake 自身的内存占用与源端 Redis 的内存占用无直接关系。因为 redis-shake 是逐 key 解析发送的，所以 redis-shake 的峰值内存由源端 Redis 源端的体积较大的 key 决定。如果 redis-shake 内存占用较多，可以考虑修改配置文件，降低同步 pipeline 的值：pipeline_count_limit。

# redis-shake 2.x 系列文档（停止维护、答疑）
- [redis-shake 2.x 常见问题](https://github.com/alibaba/RedisShake/wiki/redis%E2%80%90shake-2.x-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)
- README：https://github.com/alibaba/RedisShake/blob/develop/conf/redis-shake.conf
- conf：https://github.com/alibaba/RedisShake/blob/develop/README.md
