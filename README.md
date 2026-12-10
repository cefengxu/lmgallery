<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/a2e92964-2a47-4329-957d-2c62c1bbb80b

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## SerpApi 支持的图搜引擎

在 `.env` 中通过 `SERPAPI_IMAGE_ENGINE` 配置 `/api/search/serpapi`（Archive 页）使用的引擎，目前支持以下 4 种：

- `google_images` — Google Images
- `google_images_light` — Google Images Light
- `bing_images` — Bing Images
- `yahoo_images` — Yahoo Images

第三方开源组件合规声明见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。
