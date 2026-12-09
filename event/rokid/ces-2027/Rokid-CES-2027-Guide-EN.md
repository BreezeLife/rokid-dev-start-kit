# CES 2027 · Rokid Glasses Hackathon Team Guide

## 1. Choose one way to build

| Route | Get started |
|---|---|
| **A · Build in AIUI Studio** | Choose **Create with Coding**, enable the built-in `aiui-dev` skill, and describe your idea. Use **Code** to review or edit the generated project. [Open AIUI Studio Global](https://aiui-global.rokid.com/) |
| **B · Build in a third-party vibe coding tool** | Send the two lines below as one message to Codex, Claude Code or Cursor. Replace the second line with your product brief. Once you have built and tested the project locally, import the folder containing `app.json` into Studio from your computer or GitHub. [Team coding skill](https://github.com/BreezeLife/rokid-aiui-agent-skill) |

**Route B · Copy this prompt**

```text
use skill https://github.com/BreezeLife/rokid-aiui-agent-skill
Build a Rokid Glasses checklist for booth setup crews. Each temple tap shows the next item. After the last item, show “Ready.”
```

**Voice Agent is optional.** For spoken questions and answers, try Agora. Unzip the voice skill in your local project and run `npx skills add ./rokid-agora-voice-agent`. For an augmented reality (AR) experience that needs live audio or video calls, consider Agora RTC. [Voice skill ZIP](./rokid-agora-voice-agent.zip) · [Voice Agent tutorial](https://breezelife.github.io/rokid-dev-start-kit/build/agora-voice-agent/) · [Agora RTC docs](https://docs.agora.io/en/realtime-media/rtc/get-started-sdk)

## 2. Simulate in Studio, then test on glasses

For either route, open **Simulator → Preview**. Tap through the checklist until you see “Ready.” Then choose a device test.

- **With a development cable**, connect the glasses to your computer, allow USB debugging, and use the AIX CLI to install and launch the project. [Wired debugging guide](https://open.rokid.com/aiui/guide/debug/cli_device_debug?lang=en-US&version=0.19.0)
- **Without a development cable**, select **Device Debug → Package and Save**. When you see **Synced**, sign in to Hi Rokid on your phone with the same account and pair the glasses. Open **Settings → Developer Options → AIUI → Update glasses resource**. After the download, say “Hi Rokid, open Booth Checklist” using your agent’s name. Run through the checklist on the glasses. [On-device testing guide](https://open.rokid.com/aiui/guide/debug/real_device_debug?lang=en-US&version=0.19.0)

## 3. Optional store publication

Once the glasses test passes, open **Build & Review** in Studio. Add listing details, permission purposes, an icon and 3–5 previews including at least one image and one video. Select **Submit for Review**. [Publishing guide](https://open.rokid.com/aiui/guide/quickstart/quickstart?lang=en-US&version=latest)

## 4. Enter Spatial Joy

Your CES hackathon team can register for Spatial Joy while you build. Complete the separate form with your team details and project proposal. [Register for Spatial Joy](https://spatialjoy.rokid.com/signup?eventId=15)

**Developer resources**　[Rokid Pioneer DevKit](https://breezelife.github.io/rokid-dev-start-kit/build/) · [AIUI developer docs](https://open.rokid.com/aiui/guide/quickstart/intro?lang=en-US&version=0.19.0) · [Glasses design guide](https://open.rokid.com/aiui/design/visual/monochrome?lang=en-US&version=0.19.0)
