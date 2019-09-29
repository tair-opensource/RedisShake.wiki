用户可以通过restful监控指标查看内部运行状况，默认的restful端口是9320:
```
vinllen@ ~/code/redis-shake/bin$ curl 127.0.0.1:9320/metric | python -m json.tool
[
    {
        "StartTime": "2019-09-29T12:35:43Z",
        "PullCmdCount": 0,
        "PullCmdCountTotal": 0,
        "BypassCmdCount": 0,
        "BypassCmdCountTotal": 0,
        "PushCmdCount": 0,
        "PushCmdCountTotal": 0,
        "SuccessCmdCount": 0,
        "SuccessCmdCountTotal": 0,
        "FailCmdCount": 0,
        "FailCmdCountTotal": 0,
        "Delay": "null ms",
        "AvgDelay": "null ms",
        "NetworkSpeed": 0,
        "NetworkFlowTotal": 0,
        "FullSyncProgress": 97,
        "Status": "full",
        "SenderBufCount": 0,
        "ProcessingCmdCount": 0,
        "TargetDBOffset": 0,
        "SourceDBOffset": 0,
        "SourceAddress": "xx.xx.xx.xx:30551",
        "TargetAddress": [
            "xx.xx.xx.xx:30661"
        ],
        "Details": null
    }
]
```
下面我来具体解释一下各个指标的含义：
* StartTime: 进程启动时间
* PullCmdCount: 增量阶段，1秒内从源端拉取的命令个数
* PullCmdCountTotal: 启动至今，增量阶段，从源端拉取的命令总个数
* BypassCmdCount: 增量阶段，1秒内从源端拉取后过滤的个数
* BypassCmdCountTotal: BypassCmdCount总的计数
* PushCmdCount: 增量阶段，1秒内尝试写目的端的个数
* PushCmdCountTotal: PushCmdCount总的计数
* SuccessCmdCount: 增量阶段，1秒内成功写入目的端的命令个数
* SuccessCmdCountTotal: SuccessCmdCount总的计数
* FailCmdCount: 增量阶段，1秒内成功写入目的端的失败个数
* FailCmdCountTotal: FailCmdCount总的计数
* Delay: 增量阶段1秒内的延迟
* AvgDelay: 平均延迟
* NetworkSpeed: 1s内的网络流程
* NetworkFlowTotal: NetworkSpeed总的计数
* FullSyncProgress: 全量同步百分比进度，如果全量结束则为100
* Status: 当前同步阶段，full表示全量，incr表示增量
* SenderBufCount: 内部发送队列长度，通常不需要关心
* ProcessingCmdCount: 当前处理的个数
* TargetDBOffset: 目的端的offset
* SourceDBOffset: 源端的offset
* SourceAddress: 源端地址
* TargetAddress: 目的端地址
* Details: 存储一些额外信息