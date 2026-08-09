# MiniMax H3 Studio

> 为 MiniMax H3 视频创作打造的桌面工作台：统一管理提示词、参考素材、ComfyUI / RunningHub 工作流、任务队列与生成结果。

![Version](https://img.shields.io/badge/version-v0.1.10-f97316)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-2563eb)
![Distribution](https://img.shields.io/badge/client-freeware-16a34a)
![Source](https://img.shields.io/badge/source-proprietary-52525b)

[下载 H3 Studio](https://pan.quark.cn/s/850b6a34d272) · [下载 H3 全套模型](https://pan.quark.cn/s/f38d429fb781) · [观看视频介绍](https://www.bilibili.com/video/BV1Ncu268EwT/) · [H3 官方使用帮助](https://vrfi1sk8a0.feishu.cn/wiki/FIWjwgL33ipnkekzk30crmKUnIh)

## 下载资源

| 资源 | 说明 | 下载地址 |
| --- | --- | --- |
| MiniMax H3 Studio | macOS / Windows 桌面工作台 | [夸克网盘下载](https://pan.quark.cn/s/850b6a34d272) |
| MiniMax H3 全套模型 | 用于本地 ComfyUI 部署的模型资源 | [夸克网盘下载](https://pan.quark.cn/s/f38d429fb781) |
| GitHub Releases | 后续版本与安装包更新 | [查看 Releases](../../releases) |

功能演示与使用介绍：[在哔哩哔哩观看 MiniMax H3 Studio 视频](https://www.bilibili.com/video/BV1Ncu268EwT/)

## 这是什么

MiniMax H3 Studio 是由 **HooToo** 开发的桌面视频创作工具。它把原本分散在工作流、节点参数、参考素材和云端任务中的操作，整理为一套直观、可重复的创作流程。

你可以在一个界面中完成素材编排、分镜撰写、提示词优化、生成参数设置、算力选择、任务提交、进度查看和结果管理。无论使用自己的本地 ComfyUI，还是通过 RunningHub 调用云端工作流，都不需要反复修改工作流 JSON。

本软件是工作流客户端，不提供 MiniMax H3 模型、GPU 算力或第三方 API 额度。

## 界面预览

### H3 工作台

集中完成多模态素材编排、分镜提示词、生成参数和本地 / 云端算力选择。

![MiniMax H3 Studio 工作台](assets/screenshots/h3-studio-workbench.png)

### ComfyUI 工作流设置

支持多个 ComfyUI 服务地址，并为五种创作模式分别导入 API 工作流、识别节点和维护参数映射。

![MiniMax H3 Studio ComfyUI 工作流设置](assets/screenshots/h3-studio-comfyui-settings.png)

## 核心能力

- **五种 H3 创作模式**：文生视频、首帧、尾帧、首尾帧和全能参考。
- **多模态素材编排**：全能参考可组合图片、视频与音频，支持拖拽添加、预览和排序。
- **本地与云端自由选择**：支持本地 ComfyUI、RunningHub 国内站 / 国际站，也可双端同时提交用于效果对比。
- **多节点任务分发**：可连接多台本地或局域网 ComfyUI，并向选中的服务同时分发任务。
- **智能队列调度**：展示等待、运行、完成和失败状态，并根据 RunningHub 账户并发容量安排云端任务。
- **H3 提示词优化**：内置官方格式规则和多种创作模板，支持基础、制作级和完整三档优化深度。
- **开放的 LLM 连接**：可使用 RunningHub LLM、自定义 OpenAI 兼容 API，或 Ollama / OpenAI 兼容的本地模型网关。
- **自定义 Prompt Skill**：可导入自己的提示词规则，适配电商、品牌、短剧、动画等垂直创作流程。
- **完整运行记录**：集中查看任务进度、节点日志、错误信息、历史结果和本地输出文件。
- **桌面硬件监控**：实时查看 CPU、内存、GPU 和显存状态，方便了解本机运行负载。

## 支持的创作模式

| 模式 | 输入 | 适合场景 |
| --- | --- | --- |
| 文生视频 | 文字提示词 | 从零构思画面、快速验证创意 |
| 首帧 | 1 张首帧图 | 延展已有画面、控制镜头起点 |
| 尾帧 | 1 张尾帧图 | 控制镜头落点、完成自然收束 |
| 首尾帧 | 首帧图 + 尾帧图 | 补全两个关键画面之间的运动与叙事 |
| 全能参考 | 最多 9 图、3 视频、3 音频 | 角色、场景、动作、镜头和声音的多模态参考 |

工作台可设置时长、宽高比、分辨率、随机种子和分镜内容。最终可用参数仍取决于所连接的 H3 工作流和服务端能力。

## 生成平台

| 平台 | 特点 | 需要准备 |
| --- | --- | --- |
| 本地 ComfyUI | 素材与任务留在本机，不产生云端算力费用 | 可运行的 ComfyUI、H3 工作流及对应模型环境 |
| RunningHub | 无需本地高性能显卡，可使用国内站或国际站 | RunningHub 账户、个人 API Key 和可用余额 |
| 双端模式 | 使用相同素材和参数同时生成，便于对比结果 | 至少一个本地服务与一个 RunningHub 配置 |

公开分发版默认提供 RunningHub 国内站和国际站的**全能参考**工作流配置，用户填写对应站点的个人 API Key 后即可连接。其它云端模式是否可用，以当前客户端版本和已配置工作流为准。

### RunningHub 新用户礼包

通过以下邀请入口注册，可领取 **1000 RH 币礼包**：

- [RunningHub 国内站：注册并领取 1000 RH 币](https://www.runninghub.cn/?inviteCode=rh-v1123)
- [RunningHub 国际站：注册并领取 1000 RH 币](https://www.runninghub.ai?inviteCode=rh-v1123)

礼包到账条件及有效期以 RunningHub 当前活动规则为准。

## 下载与安装

请前往 [Releases](../../releases) 下载最新版安装包：

- **macOS**：Universal DMG，同时支持 Apple Silicon 与 Intel Mac。
- **Windows**：x64 安装包。

安装后首次启动，按照欢迎页提示进入工作台即可。客户端本体可免费下载和使用，不要求购买源码。

> 请只从本项目 Releases 或作者明确提供的渠道下载安装包。如果系统提示开发者或签名警告，请先核对下载来源和文件版本，不要安装来历不明的转载包。

## 快速开始

### 方案一：使用 RunningHub

1. 打开「设置 → RunningHub」。
2. 选择国内站或国际站，填写该站点的个人 API Key。
3. 保存设置并测试连接。
4. 返回工作台，选择「全能参考」和 RunningHub。
5. 添加参考素材、填写创意需求，选择 Standard、Plus 或 Ultra 后提交任务。

算力规格、并发数量、任务费用及模型可用性由 RunningHub 账户和对应站点决定。国内站与国际站的 API Key、余额和任务互不通用。

### 方案二：连接本地 ComfyUI

1. 在 ComfyUI 中准备可以正常运行的 H3 工作流。
2. 将工作流导出为 **API 格式 JSON**，不要使用普通界面工作流 JSON。
3. 打开「设置 → 本地 ComfyUI」，填写服务地址；默认地址为 `http://127.0.0.1:8188`。
4. 导入 API JSON，检查客户端自动识别的提示词、参数和素材节点映射。
5. 保存设置、测试连接，然后返回工作台开始生成。

可以继续添加局域网或其它机器上的 ComfyUI 地址。提交时勾选多个地址，即可将同一任务分发到多台设备。

## 提示词优化

提示词优化是可选功能。未启用时，客户端会把你输入的原始提示词直接交给工作流；启用后，可先生成一份符合 H3 格式的制作级提示词，并在提交前继续编辑和确认。

支持以下模型来源：

- RunningHub LLM API；
- 自定义 OpenAI 兼容 API；
- Ollama 原生接口；
- 本地 OpenAI 兼容模型网关。

优化器会结合当前创作模式、参考素材、时长、画幅、分辨率和分镜内容组织提示词，并可检查结构、时间戳、参考标签与字符长度。模型调用可能产生第三方费用，具体以所使用的服务为准。

## 数据与隐私

- 客户端设置、任务历史和结果索引保存在本机应用数据目录。
- API Key 当前保存在本机的 `settings.json` 中，请勿分享该文件，也不要在截图或反馈中泄露密钥。
- 选择本地 ComfyUI 时，任务不会由客户端主动发送到 RunningHub。
- 使用 RunningHub、云端 LLM 或自定义在线 API 时，提示词和必要素材会发送给你所配置的第三方服务，请同时阅读对应服务的隐私政策。
- 删除客户端中的任务历史只会删除索引记录，不会自动删除已经生成的本地文件或第三方平台上的任务。

## 免费使用与源码授权

MiniMax H3 Studio 采用**免费客户端、闭源分发**的方式：

- 可免费下载、安装和使用作者发布的官方客户端安装包；
- 本仓库仅用于产品介绍、版本发布、使用交流和问题反馈；
- 本项目**不是开源软件**，不提供源码下载，也不接受将本仓库内容视为开源许可的推定；
- 未经书面授权，不得对客户端进行反编译、逆向工程、破解、修改、重新打包、出售或冒充官方版本分发；
- 如需源码交付、二次开发、企业内部部署、产品集成或商业授权，请联系作者单独购买源码授权；
- 源码授权范围、可修改范围、交付内容、更新服务和商业使用边界，以双方最终书面协议为准。

购买源码不是使用免费客户端的前提，也不会自动包含 MiniMax、RunningHub、ComfyUI 工作流、模型权重或任何第三方服务的授权。

## 常见问题

<details>
<summary><strong>客户端是免费的吗？</strong></summary>

是。作者发布的客户端安装包可以免费下载和使用。RunningHub、云端模型、API 或其它第三方服务可能产生费用，这些费用不包含在客户端中。

</details>

<details>
<summary><strong>这个仓库会公开源码吗？</strong></summary>

不会。本仓库是软件介绍与发布页面，不是源代码仓库。如需源码和相应商业授权，请联系作者洽谈。

</details>

<details>
<summary><strong>没有高性能显卡能使用吗？</strong></summary>

可以选择 RunningHub 云端工作流，不依赖本机完成模型推理。使用本地 ComfyUI 时，硬件要求由具体模型和工作流决定。

</details>

<details>
<summary><strong>可以使用自己的 ComfyUI 工作流吗？</strong></summary>

可以。客户端支持导入 API 格式工作流，并自动识别常用参数和素材节点；复杂或自定义节点请在保存前检查映射。

</details>

<details>
<summary><strong>可以转载或重新打包客户端吗？</strong></summary>

未经作者书面许可，不可以。你可以分享本项目页面或官方 Release 链接，让使用者从官方渠道下载。

</details>

## 联系与交流

- **QQ 交流群**：`543917943`
- **商务合作 / 源码授权（微信）**：`409993197`
- **项目主页**：[phantomai.top](https://phantomai.top/)
- **视频介绍**：[MiniMax H3 Studio 功能演示](https://www.bilibili.com/video/BV1Ncu268EwT/)
- **视频主页**：[哔哩哔哩 @HooToo](https://space.bilibili.com/527601196)

咨询源码授权时，建议简单说明使用场景、团队规模、是否需要二次开发及计划部署的平台，方便确认合适的授权方式。

## 反馈问题

如果你在使用中遇到问题，请在 Issues 中说明：

1. 客户端版本与操作系统；
2. 使用本地 ComfyUI 还是 RunningHub；
3. 可复现的操作步骤；
4. 已隐藏 API Key、机器码、个人路径和隐私素材的错误日志或截图。

请勿上传 API Key、授权码、未公开工作流、商业素材或包含个人信息的日志。

## 免责声明

MiniMax、H3、RunningHub、ComfyUI 及其它产品或商标归其各自权利人所有。本项目是独立开发的第三方工作流客户端，除非另有明确书面说明，不代表上述平台的官方产品或合作关系。

模型能力、服务价格、内容规则、输出权利和可用性以对应服务商的最新条款为准。使用者应确保输入素材、工作流和生成内容拥有合法权利，并自行遵守所在地法律法规及第三方平台规则。

---

Copyright © 2026 HooToo. All rights reserved.
