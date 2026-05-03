# openai-gpt-image-mcp

<p align="center">
  <a href="https://www.npmjs.com/package/@modelcontextprotocol/sdk"><img src="https://img.shields.io/npm/v/@modelcontextprotocol/sdk?label=MCP%20SDK&color=blue" alt="MCP SDK"></a>
  <a href="https://www.npmjs.com/package/openai"><img src="https://img.shields.io/npm/v/openai?label=OpenAI%20SDK&color=blueviolet" alt="OpenAI SDK"></a>
  <a href="https://github.com/SureScaleAI/openai-gpt-image-mcp/blob/main/LICENSE"><img src="https://img.shields.io/github/license/SureScaleAI/openai-gpt-image-mcp?color=brightgreen" alt="License"></a>
  <a href="https://github.com/SureScaleAI/openai-gpt-image-mcp/stargazers"><img src="https://img.shields.io/github/stars/SureScaleAI/openai-gpt-image-mcp?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/SureScaleAI/openai-gpt-image-mcp/actions"><img src="https://img.shields.io/github/actions/workflow/status/SureScaleAI/openai-gpt-image-mcp/main.yml?label=build&logo=github" alt="Build Status"></a>
</p>

---

> **This fork is updated with OpenAI's latest gpt-image-2 model (released April 2026).**

A Model Context Protocol (MCP) tool server for OpenAI's GPT-Image-2 and GPT-Image-1 image generation and editing APIs.

- **Generate images** from text prompts using OpenAI's latest models (now defaults to gpt-image-2).
- **Edit images** (inpainting, outpainting, compositing) with advanced prompt control.
- **Create structured visuals** (diagrams, infographics, charts, posters, comics) with optimized prompts.
- **Supports**: Claude Desktop, Cursor, VSCode, Windsurf, and any MCP-compatible client.

---

## 🆕 What's New in This Fork

This fork is updated with OpenAI's latest **gpt-image-2** model (released April 2026) and includes:

- **Default model**: Changed from `gpt-image-1` to `gpt-image-2` for better quality and new capabilities
- **Custom resolutions**: Support for arbitrary resolutions up to 3840px with proper validation
- **New preset sizes**: Added `2560x1440` and `3824x2144` for higher resolution outputs
- **Structured image generation**: New `create-structured-image` tool for diagrams, infographics, charts, posters, comics, UI mockups, and logos
- **Multilingual support**: Leverages gpt-image-2's improved text rendering for non-Latin languages
- **Better instruction-following**: Takes advantage of gpt-image-2's enhanced prompt adherence

---

## ✨ Features

- **create-image**: Generate images from a prompt, with advanced options (size, quality, background, custom resolutions).
- **edit-image**: Edit or extend images using a prompt and optional mask, supporting both file paths and base64 input.
- **create-structured-image**: Generate structured visuals (diagrams, infographics, charts, posters, comics, UI mockups, logos) with optimized prompts for gpt-image-2.
- **File output**: Save generated images directly to disk, or receive as base64.
- **Custom resolutions**: Support for arbitrary resolutions up to 3840px (gpt-image-2 only).
- **Multilingual support**: Improved text rendering for non-Latin languages (gpt-image-2).

---

## 🚀 Installation

```sh
git clone https://github.com/SureScaleAI/openai-gpt-image-mcp.git
cd openai-gpt-image-mcp
yarn install
yarn build
```

---

## 🔑 Configuration

Add to Claude Desktop or VSCode (including Cursor/Windsurf) config:

```json
{
  "mcpServers": {
    "openai-gpt-image-mcp": {
      "command": "node",
      "args": ["/absolute/path/to/dist/index.js"],
      "env": { "OPENAI_API_KEY": "sk-..." }
    }
  }
}
```

Also supports Azure deployments:

```json
{
  "mcpServers": {
    "openai-gpt-image-mcp": {
      "command": "node",
      "args": ["/absolute/path/to/dist/index.js"],
      "env": {
        "AZURE_OPENAI_API_KEY": "sk-...",
        "AZURE_OPENAI_ENDPOINT": "my.endpoint.com",
        "OPENAI_API_VERSION": "2024-12-01-preview"
      }
    }
  }
}
```

Also supports supplying an environment files:

```json
{
  "mcpServers": {
    "openai-gpt-image-mcp": {
      "command": "node",
      "args": [
        "/absolute/path/to/dist/index.js",
        "--env-file",
        "./deployment/.env"
      ]
    }
  }
}
```

---

## ⚡ Advanced

- For `create-image`, set `n` to generate up to 10 images at once.
- For `edit-image`, provide a mask image (file path or base64) to control where edits are applied.
- For `create-structured-image`, specify content type (diagram, infographic, chart, poster, comic, ui-mockup, logo) with title and description.
- Use `custom_size` parameter with gpt-image-2 for arbitrary resolutions (constraints: max edge < 3840px, both edges multiple of 16, aspect ratio ≤ 3:1, total pixels 655360-8294400).
- New size options for gpt-image-2: `2560x1440`, `3824x2144` (in addition to standard sizes).
- Provide an environment file with `--env-file path/to/file/.env`
- See `src/index.ts` for all options.

---

## 🧑‍💻 Development

- TypeScript source: `src/index.ts`
- Build: `yarn build`
- Run: `node dist/index.js`

---

## 📝 License

MIT

---

## 🩺 Troubleshooting

- Make sure your `OPENAI_API_KEY` is valid and has image API access.
- You must have a [verified OpenAI organization](https://platform.openai.com/account/organization). After verifying, it can take 15–20 minutes for image API access to activate.
- File paths must be absolute.
  - **Unix/macOS/Linux**: Starting with `/` (e.g., `/path/to/image.png`)
  - **Windows**: Drive letter followed by `:` (e.g., `C:/path/to/image.png` or `C:\path\to\image.png`)
- For file output, ensure the directory is writable.
- If you see errors about file types, check your image file extensions and formats.

---

## ⚠️ Limitations & Large File Handling

- **1MB Payload Limit:** MCP clients (including Claude Desktop) have a hard 1MB limit for tool responses. Large images (especially high-res or multiple images) can easily exceed this limit if returned as base64.
- **Auto-Switch to File Output:** If the total image size exceeds 1MB, the tool will automatically save images to disk and return the file path(s) instead of base64. This ensures compatibility and prevents errors like `result exceeds maximum length of 1048576`.
- **Default File Location:** If you do not specify a `file_output` path, images will be saved to `/tmp` (or the directory set by the `MCP_HF_WORK_DIR` environment variable) with a unique filename.
- **Environment Variable:**
  - `MCP_HF_WORK_DIR`: Set this to control where large images and file outputs are saved. Example: `export MCP_HF_WORK_DIR=/your/desired/dir`
- **Best Practice:** For large or production images, always use file output and ensure your client is configured to handle file paths.

---

## 📚 References

- [OpenAI Images API Documentation](https://platform.openai.com/docs/api-reference/images)

---

## 🙏 Credits

- Built with [@modelcontextprotocol/sdk](https://www.npmjs.com/package/@modelcontextprotocol/sdk)
- Uses [openai](https://www.npmjs.com/package/openai) Node.js SDK
- Built by [SureScale.ai](https://surescale.ai)
- Contributions from [Axle Research and Technology](https://axleinfo.com/)
