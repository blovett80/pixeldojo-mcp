# PixelDojo

The `pixeldojo` MCP server makes images, video, audio, short films, music videos and ads. Sign in to PixelDojo in the browser when asked; there is no API key to set.

- Generation tools wait up to 30 seconds. A result with a `jobId` is still running: check it with `pixeldojo_status`, and never resubmit, since every submission uses the user's PixelDojo credits.
- Say what you are about to render before a batch, and confirm before anything the tool quotes above about 100 credits.
- Output links expire one hour after they are made. Give the user the links and tell them to download what they want to keep, or use `pixeldojo_save`.
- Long talking videos into short clips: `pixeldojo_clipper`. The user's own footage into one edited video: `pixeldojo_editor`.
- Setup and examples: https://pixeldojo.ai/skills
