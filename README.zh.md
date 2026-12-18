# Cheso Poster × DeepSeek Harness

[English](README.md) | 简体中文

使用腾讯 [Cheso](https://cheso.ai) 创意平台，设计活动海报、促销海报和品牌宣传海报，从智能生成到团队协作，一站式搞定。

## 安装与使用

需要 DeepSeek Harness 0.2.1-rc.1 或更新版本，使用 Web profile。

```sh
dsh plugin --profile web add dsh-cheso-poster
```

在「插件 → Cheso Poster」里连接 Cheso 账号，然后描述你想设计的海报。打开产物卡即可预览。

## 使用示例

- **活动海报**。附上活动信息，输入「设计一张竖版活动海报，突出活动名称、时间和地点，为报名二维码预留位置」。
- **促销海报**。附上产品图和已确认的优惠文案，输入「设计一张促销海报，突出优惠内容、结束日期和购买方式」。
- **招募海报**。附上招募说明，输入「设计一张校园招募海报，清楚展示招募对象、截止时间和报名入口」。

## 功能

- 支持创建任务、等待结果和展示成品。Cheso 提问时，DSH 会展示问题和选项，等你回答或明确跳过。
- 每个结果在回合末尾显示为产物卡，点击文件即可在右侧栏预览。
- 任务全程在 Cheso 上执行，DSH 侧只保存对话、登录授权和短期预览地址。

| 工具 | 用途 |
| --- | --- |
| `cheso_create` | 创建任务，立即返回 `task_id` |
| `cheso_wait` | 等待任务。有提问时先等用户操作，完成后返回产物卡 |
| `cheso_stop` | 停止正在运行的 Cheso 任务 |
| `cheso_project_files` | 按项目 ID 或完整项目链接查询已有项目的文件 |
| `cheso_login` / `cheso_login_wait` | 显示授权卡，然后检查登录状态 |
| `cheso_whoami` | 查看已登录账号和积分 |
| `cheso_logout` | 清除当前站点的授权，并请求 Cheso 撤销 |
