# CES 2027 · Rokid Glasses 黑客松参赛指南

## 1. 选一种方式开发

| 路线 | 怎么开始 |
|---|---|
| **A · 直接在 AIUI Studio 开发** | 选「对话创建」，启用内置 Skill `aiui-dev`，用对话生成项目，在「代码」页查看和修改。[打开 Studio 国际站](https://aiui-global.rokid.com/) |
| **B · 用第三方 Vibe Coding 工具开发** | 把下面两行作为一条消息发给 Codex、Claude Code 或 Cursor。将第二行换成你的产品定义。开发和本地自测完成后，把含 `app.json` 的目录从本地或 GitHub 导入 Studio。[团队开发 Skill](https://github.com/BreezeLife/rokid-aiui-agent-skill) |

**路线 B · 可直接复制的提示词**

```text
use skill https://github.com/BreezeLife/rokid-aiui-agent-skill
为布展人员做一个 Rokid 眼镜清单。每轻点一次镜腿，显示下一项。全部完成后显示「准备就绪」。
```

**Voice Agent 可选。** 想让用户连续提问、听到回答，可以用 Agora（声网）。将语音 Skill 解压到本地项目，运行 `npx skills add ./rokid-agora-voice-agent`。如果增强现实（AR）体验需要实时音视频通话，可选 Agora RTC。[语音 Skill 压缩包](./rokid-agora-voice-agent.zip) · [语音 Agent 教程](https://breezelife.github.io/rokid-dev-start-kit/build/agora-voice-agent/?lang=zh) · [Agora RTC 文档](https://docs.agora.io/en/realtime-media/rtc/get-started-sdk)

## 2. 先模拟，再上眼镜

两条路线都在 Studio 打开 **Simulator → Preview**，逐项轻点，确认最后显示“准备就绪”。然后选一种真机测试方式。

- **有开发数据线**：连接电脑和眼镜，在眼镜上允许 USB 调试，用 AIX 命令行直接安装并启动项目。[有线调试步骤](https://open.rokid.com/aiui/guide/debug/cli_device_debug?lang=zh-CN&version=0.19.0)
- **没有开发数据线**：在 **Device Debug → Package and Save** 打包并保存。显示 **Synced** 后，用同一账号登录手机 Hi Rokid 并连接眼镜，打开 **眼镜设置 → 开发者选项 → AIUI → 更新眼镜资源包**。下载成功后，唤醒眼镜，说“打开布展清单”，换成自己的 Agent 名称，走一遍完整流程。[真机同步指南](https://open.rokid.com/aiui/guide/debug/real_device_debug?lang=zh-CN&version=0.19.0)

## 3. 上架智能体商店（可选）

真机跑通后，在 Studio「构建与提审」填写简介和权限用途，上传图标及 3–5 份预览素材（至少一图一视频），点 **Submit for Review**。[官方上架说明](https://open.rokid.com/aiui/guide/quickstart/quickstart?lang=zh-CN&version=latest)

## 4. 参赛 Spatial Joy

参加 CES 黑客松的队伍可以在开发期间同步报名 Spatial Joy。填写团队信息和项目计划，提交报名表即可。 [Spatial Joy 报名入口](https://spatialjoy.rokid.com/signup?eventId=15)

**开发资料**　[Rokid Pioneer DevKit](https://breezelife.github.io/rokid-dev-start-kit/build/?lang=zh) · [AIUI 开发文档](https://open.rokid.com/aiui/guide/quickstart/intro?lang=zh-CN&version=0.19.0) · [眼镜界面设计规范](https://open.rokid.com/aiui/design/visual/monochrome?lang=zh-CN&version=0.19.0)
