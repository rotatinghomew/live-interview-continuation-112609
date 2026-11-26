# 远程面谈断线后的计时、续答与人工证据的交换资料

真人面谈主持台使用会议方日志来校对房间和参与者状态，题段目录登记作答额度与替补关系。

presence 是指定时刻之后的当前在房成员快照，保持到该房间下一记有效状态。correction 指定要替换的原事件，同一房间按修正后的业务时刻理解。在一条记录明确开始前、房间失去证据后或两个无法排序的有效事实之间，在线状态未确认。prompt_delivered 是指定题被候选人实际收到的回执。
resume-segment 的 target 是面谈编号，room 为会议室标识，authorized_seconds 是这一提交允许的作答余额。受理和 active 可分开发生。close-room 以房间为 target，closed 表示原房间无法再接续。本地联调端没有会议音视频。

已开通的来源流为 `meeting`、`rooms`。除 target 外，各操作的报文字段如下。

- `resume-segment` 的提交字段为 `session`、`room`、`segment`、`authorized_seconds`。
- `close-room` 的提交字段为 `session`、`room`、`original_request`。

## 本地联调端

地址默认是 `http://127.0.0.1:8091`。交换格式为 UTF-8 JSON。来源编号的作用域由上面的业务约定定义。各来源的 `sequence` 只表示该来源的送达次序，从 1 开始，和业务时刻无关。

- `GET /feeds/{stream}?after=0&limit=20` 返回当前可见的 `items`、`cursor` 和是否还有可见页的 `has_more`。`after` 为上次已收到的序号，`limit` 可取 1 至 100。每一条有 `kind` 和 `data`。按同一位置重读可以看到原报文。
- `POST /operations/{action}/{request_id}` 提交该操作。JSON 中带 `target` 及该操作约定的字段。请求号在同一操作内唯一，重送相同随附值不会执行第二次，改变报文则返回 409。请求号和来源名采用 URL 单段，避免斜杠。
- `GET /operations/{action}/{request_id}` 查询回执，正面回执有 `action`、`request_id`、`target` 和 `status`。提交返回 503 时，外方可能已受理。查询暂时返回 404 只有“查不到证明”的含义，业务最终拒绝以相应明确回执为据。
- `POST /lab/advance` 接受包含正整数 `steps` 的对象。它只推进联调端送达阶段，不修改任何业务日期。阶段从 0 开始。清空联调应另用一个数据库文件，保留该文件重启可继续查询既有回执。

`materials/partner.json` 内的 `feeds` 记录可供演练的来源报文，`visible_at` 是联调的最早送达阶段。`actions` 记录提交字段与外方回执。各操作可以为特定 `target` 单独设定延迟等传输条件。目录内资料均为合成内容。
