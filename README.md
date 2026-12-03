# 出海拼货的量方门复测与舱位兑现

使用 Node.js 24 和 npm。设备标识、工况和往来订单均为本地合成资料。

## 现场资料

`portals` 描述主门和副门。 `DIM` 的 `pass` 是一次过门，`face` 只描述一个方向，缺另面时不可假定体积。`bundles` 的 `kind` 是绑包或拆包。 `vans` 的 `cube` 及 `maxSide` 分别为总合成方量与最大单件边。`ship` 的 `put` 是真实装载，`reserved` 是预留，`take` 是卸车。`together` 列出必须同车的箱件。

完整测量用同一个 `pass`，两个观测各指同一实物。尺寸数组各为平面长度的合成记录，两个方向共同的长边以实际门校验误差为准，无法一致时应复测。 `transfer` 由两车的不同装载员回执提供。

## 本地设备通讯

合成设备可在不同终端独立运行。同一资料可拆成各自的 JSON 文件，保留所需的来件流。默认监听 127.0.0.1 的临时端口，启动时输出端口 JSON。第二个参数可指定本地端口。

    node tools/device-station.mjs inputs.json
    npm test

从 GET /events 读取来件，以 stream 标明资料顶层的数组名。after 是已读取条数，从 0 开始，limit 为本页最多读多少条。该端点返回 stream、items、next、complete。items 每项有 offset 和原 event。偏移用于重复读取，不是设备动作号或时间。

向 POST /commands 发送 JSON，包含请求 id 和 data。替身把原始来件输出到标准输出，用 HTTP 202 及同一个 id 回复 received。这只是传输收讫；设备实况和动作结果以各业务来件为准。
