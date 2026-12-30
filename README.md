# 同账免费定时唤醒

这个公开仓库只包含 GitHub Actions 定时任务，不包含同账源码、数据库连接、账号或密钥。

- `keepalive.yml` 每 5 分钟访问一次 `https://tongzhang.onrender.com/health`
- Render 免费实例通常在约 15 分钟无访问后休眠，因此 5 分钟间隔可减少保存前的冷启动
- `repo-heartbeat.yml` 每月更新一次活动标记，避免公开仓库 60 天无提交后计划任务被 GitHub 暂停
- GitHub Actions 的计划任务可能因平台繁忙延迟数分钟

如需停止，删除本仓库的 Actions 工作流或归档本仓库即可。删除后应用仍正常运行，只是 Render 闲置后重新进入休眠。
