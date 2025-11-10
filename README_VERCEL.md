部署到 Vercel（Serverless） - 快速指南

说明
- 本样板把 cloud bridge 改为 Vercel Serverless 函数（目录 /api）。
- API:
  - POST /api/pushWeather  (body: { deviceId, city?, temp?, desc? })
  - GET  /api/latestWeather?deviceId=...  返回 { valid: true, data: { city,temp,desc,ts } }
- 重要：当前实现使用进程内内存（global.__WEATHER_STORE）保存数据。这在 Vercel 的 serverless 环境中不是持久可靠的（不同函数实例之间不共享内存、可能在冷启动时丢失）。此实现适合开发/演示。生产请参考下方“生产建议”。

本地测试（使用 vercel CLI）
1. 安装 Vercel CLI：
   npm i -g vercel
2. 在目录下运行：
   vercel dev
   这会在本地启动 serverless 环境并监听请求（默认 http://localhost:3000）。
3. 测试 POST：
   curl -X POST http://localhost:3000/api/pushWeather -H "Content-Type: application/json" -d '{"deviceId":"dev1","city":"Beijing","temp":"20","desc":"Sunny"}'
4. 测试 GET：
   curl "http://localhost:3000/api/latestWeather?deviceId=dev1"

部署到 Vercel（生产）
1. 登录并初始化项目
   vercel login
   在仓库目录执行：vercel --prod
   按提示关联或创建项目。
2. 设置环境变量（在 Vercel Dashboard → Project → Settings → Environment Variables）
   - WEATHER_TOKEN  （推荐设置强随机串）
   把该 token 在小程序/ESP 请求时作为 x-api-key header 或 ?token=... 参数发送。
3. 部署（如果使用 vercel CLI）：
   vercel --prod

生产建议（持久化与可靠性）
- 上面 serverless 实现仅适合演示/开发。生产环境请选用持久化后端：
  1) Upstash Redis（serverless-friendly）或其他云 Redis：
     - 小程序 POST 到 /pushWeather（或直接写到云），并把数据写入 Upstash。
     - 设备通过 /latestWeather 或直接访问 Upstash 拉取数据。
     - Upstash 提供 REST API 与 SDK，适合 Vercel。
  2) 使用 Vercel KV（若可用）或托管数据库（MongoDB Atlas、Firebase Realtime DB、Firestore 等）。
  3) 使用消息中间件（MQTT Broker）做实时推送：云端把天气发布到特定设备主题，设备订阅该主题。

我可以为你继续：
- A) 把 serverless 函数改为使用 Upstash（需要你提供 Upstash REST URL + token 或我给出接入步骤）。
- B) 帮你把当前代码推到 GitHub 并一键用 vercel CLI 部署。你需要提供 GitHub 授权或自己在本地运行 vercel --prod。
- C) 给出 ESP 端轮询 /latestWeather 的具体代码片段与示例（我会把示例放到你的 ESP 源文件）。

选择下一步：A / B / C。