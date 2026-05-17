---
contentType: howto
title: Build a Faceless Reels Auto-Generator
description: Automate AI-generated faceless video reels — script, voiceover, stock footage assembly, and social media posting — using n8n.
---

# Build a Faceless Reels Auto-Generator

This workflow replicates the core pipeline of tools like FacelessReels: schedule a daily run, generate an AI video script, create a voiceover, assemble stock footage into a reel, and post it automatically to Instagram, TikTok, and YouTube Shorts.

[[ workflowDemo("file:///advanced-ai/examples/faceless_reels_auto_generator.json") ]]

## How it works

The workflow runs automatically on a daily schedule and moves through four stages:

1. **Content generation**: The [Schedule Trigger](/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/index.md) fires at a configured time each day. A [Set](/integrations/builtin/core-nodes/n8n-nodes-base.set.md) node defines the niche (for example, "historical mysteries"), voice ID, target duration, and hashtags. An [HTTP Request](/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/index.md) node calls the OpenAI Chat Completions API, asking GPT-4o mini to return a structured JSON script with a title, six short sentences, stock video search keywords, and a social caption. A [Code](/integrations/builtin/core-nodes/n8n-nodes-base.code.md) node parses the JSON response and normalises the fields for downstream nodes.

2. **Media generation**: A second HTTP Request node calls the ElevenLabs text-to-speech API, converting the script text into a natural-sounding MP3 voiceover using the selected voice. Another HTTP Request node queries the Pexels video search API for royalty-free portrait-orientation stock clips matching the first search keyword.

3. **Video assembly**: An HTTP Request node submits a render job to the Shotstack cloud video editing API. The render timeline stacks three stock video clips end-to-end (15 seconds each), overlays the AI voiceover as a soundtrack, and adds a title caption with fade transitions. The output is an MP4 in 9:16 portrait format at 30 fps. A [Wait](/integrations/builtin/core-nodes/n8n-nodes-base.wait.md) node pauses for 30 seconds, then a polling HTTP Request checks the render status. An [IF](/integrations/builtin/core-nodes/n8n-nodes-base.if.md) node routes the flow: if the render status is `done` it proceeds to publishing; if not, the workflow loops back through the Wait node to check again.

4. **Publishing**: Once the render URL is available, three HTTP Request nodes post the reel to Instagram (via the Meta Graph API container-and-publish pattern), TikTok (via the TikTok Content Posting API), and YouTube Shorts (via the YouTube Data API v3 resumable upload endpoint).

## Prerequisites

You need API credentials for the following services:

- **OpenAI** — for script generation ([platform.openai.com](https://platform.openai.com)). Create an API key and add it to n8n as an HTTP Header Auth credential named `OpenAI API Key` with header name `Authorization` and value `Bearer <your-key>`.
- **ElevenLabs** — for text-to-speech voiceover ([elevenlabs.io](https://elevenlabs.io)). Create an API key and add it as an HTTP Header Auth credential named `ElevenLabs API Key` with header name `xi-api-key`.
- **Pexels** — for royalty-free stock video ([pexels.com/api](https://www.pexels.com/api/)). Add your API key as an HTTP Header Auth credential named `Pexels API Key` with header name `Authorization`.
- **Shotstack** — for cloud video rendering ([shotstack.io](https://shotstack.io)). Add your API key as an HTTP Header Auth credential named `Shotstack API Key` with header name `x-api-key`.
- **Instagram Graph API** — for posting reels ([developers.facebook.com](https://developers.facebook.com)). You need a Meta app with the `instagram_basic` and `instagram_content_publish` permissions. Store your User ID in the n8n variable `INSTAGRAM_USER_ID` and your access token in `INSTAGRAM_ACCESS_TOKEN`.
- **TikTok Content Posting API** — for posting to TikTok ([developers.tiktok.com](https://developers.tiktok.com)). Add your OAuth bearer token as an HTTP Header Auth credential named `TikTok API Key` with header name `Authorization`.
- **YouTube Data API v3** — for uploading YouTube Shorts ([console.cloud.google.com](https://console.cloud.google.com)). Add your OAuth bearer token as an HTTP Header Auth credential named `YouTube API Key` with header name `Authorization`.

## Key features

This workflow uses:

- [Schedule Trigger](/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/index.md): runs the workflow automatically at a set time each day, with no manual intervention needed.
- [Set](/integrations/builtin/core-nodes/n8n-nodes-base.set.md): a single configuration node where you control the niche, ElevenLabs voice ID, target video duration, posting platforms, hashtags, and visual style.
- [HTTP Request](/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/index.md): used throughout the workflow to call OpenAI, ElevenLabs, Pexels, Shotstack, Instagram, TikTok, and YouTube APIs.
- [Code](/integrations/builtin/core-nodes/n8n-nodes-base.code.md): parses the structured JSON response from OpenAI and prepares the data fields used by downstream nodes.
- [Wait](/integrations/builtin/core-nodes/n8n-nodes-base.wait.md): pauses execution to allow time for Shotstack to complete the render job before polling for the result.
- [IF](/integrations/builtin/core-nodes/n8n-nodes-base.if.md): checks the render status field and routes the flow either to publishing (when `done`) or back to the Wait node (when still processing), creating a polling loop.

## Setting it up

1. **Import the workflow**: copy the workflow JSON and import it into your n8n instance.

2. **Add credentials**: for each HTTP Request node, open the node and select or create the credential matching the service. See the [Prerequisites](#prerequisites) section for details on each credential.

3. **Set n8n variables**: in your n8n instance settings, create the variables `INSTAGRAM_USER_ID` and `INSTAGRAM_ACCESS_TOKEN` for the Instagram posting node.

4. **Configure your niche**: open the **Configure Niche** Set node and update the `niche` value to the topic you want (for example, `"space exploration"` or `"ancient civilizations"`). Optionally adjust the `voice_id` (find IDs in your ElevenLabs account), `video_duration`, and `hashtags`.

5. **Test manually**: before activating, run the workflow manually to verify each API call succeeds. Check that the Shotstack render completes and that the video URL is accessible.

6. **Activate**: toggle the workflow to active. It will run daily at 09:00 according to the Schedule Trigger configuration. Adjust the `triggerAtHour` parameter to change the posting time.
