# 配置开关的互斥分流与跨请求变体承诺

rollout 为 0–100。group 为声明互斥的组。requires 形如 [开关,变体]。used 的 occurred 表示仿真 SDK 实际采用时间，at 表示收到时间。 业务时点相同的采用与停用按已记录的发生先后处理。采用事实需绑定开关和实际会话。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **policy**　rev/experiment/flags；flag 含 name、variant、rollout，group、requires、prio 与 attrs 可选。
- **pick**　session/subject/attrs/names，请求一组开关。
- **used**　session/name/variant/occurred 实际采用。
- **kill**　name/variant 紧急停用。
- **resume**　session 请求后续使用资格。
- **restart**　服务重启。
- **inspect**　查看 session、subject 或 flag。

## 示例

- late-exposure-after-kill.jsonl
- exclusive-winner-breaks-dependent-choice.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
