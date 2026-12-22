# MF-TAD V5.8

基于阶段感知与多端协同的 HTTP 慢速拒绝服务攻击检测原型。
## 1. 项目简介

- **目标**：检测 HTTP 慢速攻击（Slowloris / Slow Read / 队列型慢速请求），把误报归因到网络抖动或控制路径异常，而不是简单地把“慢”当成攻击。
- **核心思想**：把一次 HTTP/1.x 会话拆成 `tcp / header / body / output` 阶段，逐阶段检查停滞；用健康端点（同路径回显）确认是链路问题还是服务端被拖住；再用受理事件（ admissions ）时间确认是否形成排队。
- **课程**：《信息安全技术》期末课程设计。

---

## 2. 运行截图

### 2.1 单条记录查看

```bash
python3 inspect_trace.py normal/queue-222-60-64/trace.json --queue
```

输出示例：

```json
{
  "advisories": [],
  "queue": {
    "edge": 2.5,
    "hard": 2.5,
    "confirmed": 7.5,
    "state": "queue"
  }
}
```


### 2.2 回归测试

```bash
python3 -m unittest -v audit58
```


### 2.3 一键复算入口

源码仓库没有附带输入记录，直接运行 `run.sh` 会在校验 `inputs.sha256` 时停止；把完整发布包的记录目录和清单放回同一目录即可复算。

```bash
bash run.sh
```



### 2.4 离线结果样例

以下是完整发布包离线运行后得到的统计图表：

<img width="1049" height="588" alt="image" src="https://github.com/user-attachments/assets/286ec736-3422-4304-9705-e5ed88997957" />


各攻击阶段的检测 F1（正常网络 vs 模拟弱网）：

<img width="1033" height="456" alt="image" src="https://github.com/user-attachments/assets/b0b81bc3-9cdb-462a-bd5e-b2a2ee1671a7" />

