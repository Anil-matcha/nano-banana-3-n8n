# Nano Banana n8n Node for Muapi

A focused n8n community-node source package for image generation and editing through [Muapi](https://muapi.ai)'s currently available Nano Banana Pro routes. The Nano Banana 3 landing page is a watchlist: Nano Banana 3 is unconfirmed, has no Muapi endpoint, and is not called by this package. This node uses `nano-banana-pro` and `nano-banana-pro-edit` until a Nano Banana 3 route and schema are confirmed.

## Related Projects

- [Nano Banana 3 API watchlist](https://muapi.ai/nano-banana-3) — current status and confirmed availability.
- [Nano Banana API](https://muapi.ai/nano-banana-api) — available Nano Banana models and API details.
- [Nano Banana 3 API examples](https://github.com/Anil-matcha/Nano-Banana-3-API) — Python, JavaScript, and cURL examples for the live Pro routes.
- [Nano Banana MCP](https://github.com/Anil-matcha/nano-banana-3-mcp) — call the same generation and edit routes from MCP clients.
- [Nano Banana ComfyUI nodes](https://github.com/Anil-matcha/nano-banana-3-comfyui) — visual image workflows.
- [Muapi n8n community nodes](https://github.com/Anil-matcha/n8n-nodes-muapi) — the full multi-model node package.

## Node

**Nano Banana on Muapi** supports two operations:

| Operation | Route | Required fields |
| --- | --- | --- |
| Generate | `POST /api/v1/nano-banana-pro` | `prompt` |
| Edit | `POST /api/v1/nano-banana-pro-edit` | `prompt`, 1–8 public image URLs |

Both operations accept `aspect_ratio` and `resolution`, submit an asynchronous job, poll for completion, and return the final response with its `request_id`. Requests can spend Muapi credits. Local images should be uploaded using Muapi's [file upload endpoint](https://muapi.ai/docs/api-reference) before using the Edit operation.

## Install for development

This repository contains the community-node source; it is not published to npm yet.

```bash
git clone https://github.com/Anil-matcha/nano-banana-3-n8n.git
cd nano-banana-3-n8n
npm install
npm run build
```

For local n8n development, link the built package into your n8n custom-node directory or use n8n's documented community-node development workflow. Create a **Nano Banana Muapi API** credential with a Muapi API key before running the node.

## Credentials

The credential sends the key in the `x-api-key` header and checks it with Muapi's account-balance endpoint. Create a key at [muapi.ai/access-keys](https://muapi.ai/access-keys). Keep keys in n8n credentials; never put them in workflow JSON or commit them to Git.

## Request parameters

- `aspect_ratio`: `1:1`, `3:4`, `4:3`, `9:16`, `16:9`, `3:2`, `2:3`, `5:4`, `4:5`, or `21:9`.
- `resolution`: `1k`, `2k`, or `4k`.
- Edit `imageUrls`: comma-separated, publicly accessible image URLs (1–8).

See the [Nano Banana API page](https://muapi.ai/nano-banana-api) for current model availability and pricing.

## License

MIT
