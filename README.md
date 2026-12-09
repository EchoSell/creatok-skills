# CreatOK Skills

AI Agent skills for TikTok creators, sellers, and operators:

- **research** trending TikTok videos and photo posts
- **analyze** TikTok videos (script, storyboard, conversion logic)
- **recreate** a reference video for your own product
- **generate** TikTok videos
- **generate** AI images
- **create digital humans** (avatars) and use them in identity-preserving videos
- **create product photo carousels** and adapt reference carousels
- **edit and enhance videos** by replacing elements, removing subtitles or watermarks, and upscaling
- **upscale images** and manage media assets
- **publish to TikTok** and analyze authorized TikTok Shop performance

The skills are a thin layer over the **`creatok` CLI**, which handles all API
interaction (auth, upload, generation, polling, artifacts). You install the CLI,
and the CLI installs the skills.

## Platform plugins

For the CreatOK Plugins download, compatibility status, and marketplace distribution, see [platform plugins](PLUGIN-RELEASES.md).

## CLI updates

See the [CLI changelog](CHANGELOG.md) for release notes before upgrading.
Check your installed version with `creatok version`, then update with
`npm install -g @creatok/cli@latest` and run `creatok skills install` to sync
your skills.

## Install

**Requires** Node.js 18+ and npm.

### 1. Install the `creatok` CLI

```bash
npm install -g @creatok/cli
```

Verify:

```bash
creatok version
```

### 2. Install the skills

The skills ship embedded in the CLI, so they always match the CLI version:

```bash
creatok skills install
```

This detects and writes into your agent's skill directory (`~/.claude/skills`,
`~/.codex/skills`, or `~/.agents/skills`). If your agent stores skills somewhere
else — or `creatok skills install` didn't pick it up — point it explicitly:

```bash
creatok skills install --dir ~/.codex/skills
```

Restart your agent (Claude Code, OpenClaw, Codex) and the skills appear.

To keep skills in sync after a CLI upgrade, `creatok doctor` reports any drift;
just run `creatok skills install` again.

## Sign in to CreatOK

Run the following command and complete the browser sign-in and workspace
authorization:

```bash
creatok auth login
```

To check your sign-in status, run `creatok auth status`. On a machine without
a browser, use `creatok auth login --no-browser` and follow the prompts.

## How to use

Just say things like these to your agent:

Find trending TikTok content:

```text
Find trending TikTok videos about skincare and show me the results.
```

Analyze a TikTok video:

```text
Analyze this TikTok video for me: https://www.tiktok.com/@xxx/video/123
```

Rewrite a reference video for your own product:

```text
Use this TikTok as a reference and rewrite it for my product: https://www.tiktok.com/@xxx/video/123
```

Generate a new video:

```text
Generate a TikTok-style video for a pet store opening. Make it upbeat and memorable.
```

Generate an AI image:

```text
Generate an image of a sunset over mountains in 4K resolution
```

Create and use a digital human (avatar):

```text
Create a digital human from these photos, then use it in a talking product video
```

Create a product photo carousel:

```text
Turn these product photos into a shoppable carousel for my skincare product.
```

Replace an element in a video:

```text
Replace the product in this video with the product in my reference images.
```

Remove subtitles or a watermark, or upscale a video:

```text
Remove the burned-in subtitles from this video and upscale the result.
```

```text
Remove the watermark from this video.
```

Upscale an image or manage assets:

```text
Upscale this product image and save it to my asset library.
```

Publish to TikTok:

```text
Help me publish this video to my connected TikTok account.
```

Analyze TikTok Shop performance:

```text
Analyze my TikTok Shop sales and top-performing products for the last 30 days.
```

Check an existing generation task:

```text
Check this video generation task for me: task_xxx
```

## What these skills are good for

- discovering trending TikTok videos and photo posts
- analyzing selling videos and breaking down viral scripts
- recreating competitor or reference videos for your own product
- generating a final video from an approved script or brief
- generating AI images for marketing, social media, or creative projects
- creating digital humans (avatars) for identity-preserving talking videos
- creating shoppable product carousels and adapting reference carousels
- replacing people, products, clothing, objects, or scenes in a video
- removing burned-in subtitles or watermarks and upscaling videos
- upscaling images and organizing media assets
- publishing videos and photos to connected TikTok accounts
- reviewing authorized TikTok Shop sales, products, videos, and other performance data
- recovering an interrupted generation task without starting over

## FAQ

**I installed the CLI but the skills don't show up.**
Run `creatok skills install`, then restart your agent.

**`creatok doctor` says my skills are out of sync.**
Run `creatok skills install` to resync them to the current CLI version.

**I'm signed in but calls still fail.**
- Run `creatok auth status` to check which credential the CLI is using. If needed, run `creatok auth login` again.
- If you previously configured `CREATOK_API_KEY`, unset it so the CLI uses your OAuth sign-in.
- Check your machine can reach [creatok.ai](https://www.creatok.ai).
- If failures persist, upgrade the CLI: `npm install -g @creatok/cli@latest` (if that reports `ETARGET`, add `--registry=https://registry.npmjs.org` to bypass a lagging npm mirror).

**Where did the old `cp skills/* ~/.claude/skills` install go?**
The skills are now distributed through the CLI (`creatok skills install`) so
their content always matches the CLI version. The old copy-the-folder method is
no longer used.
