# 同账免费定时唤醒

这个公开仓库只包含 GitHub Actions 定时任务，不包含同账源码、数据库连接、账号或密钥。

- `keepalive.yml` 持续轮询 `https://tongzhang.onrender.com/health`：实例已在线时每 3 分钟访问一次；如果实例刚休眠，会每 10 秒重试直到唤醒成功，避免一次 502 就退出
- 单次任务运行约 5 小时 40 分钟；GitHub Actions 每 5 分钟的计划触发会在队列中等待接续，`cancel-in-progress: false` 保证当前任务不会被新触发取消
- Render 免费实例通常在约 15 分钟无访问后休眠，上述轮询可让单个免费实例保持在 750 小时/月的免费额度内持续在线
- `repo-heartbeat.yml` 每月更新一次活动标记，避免公开仓库 60 天无提交后计划任务被 GitHub 暂停
- GitHub Actions 的计划触发可能因平台繁忙延迟；任务内的持续轮询用于覆盖这些间隔

如需停止，删除本仓库的 Actions 工作流或归档本仓库即可。删除后应用仍正常运行，只是 Render 闲置后重新进入休眠。
