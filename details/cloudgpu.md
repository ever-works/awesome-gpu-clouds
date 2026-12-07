## Overview

CloudGPU provides on-demand GPU rentals (billed by the minute or by the started hour, depending on the offer) and an OpenAI-compatible model API (`https://cloudgpu.app/v1`) from one prepaid balance.

## GPU Options

- NVIDIA RTX 3090 / RTX 4090 / RTX 4090 48GB / RTX 5090
- NVIDIA L40S
- NVIDIA A100 80GB / H100 / H200 / B200

Live GPU availability is published on <https://cloudgpu.app/deploy>.

## Key Features

- On-demand GPU instances with preconfigured templates for ComfyUI, Ollama, and vLLM
- OpenAI-compatible model API on the same prepaid balance (<https://cloudgpu.app/api>)
- Free GPU VRAM calculator covering 100 open-weight LLMs (<https://cloudgpu.app/gpu-vram-calculator>)
- Official MCP server (`cloudgpu-mcp` via `npx -y cloudgpu-mcp` or Streamable HTTP at `https://cloudgpu.app/mcp`) enabling AI agents to check GPU fit, quote, rent within approved limits, and destroy instances (<https://cloudgpu.app/docs/mcp>)

## Pricing Model

Paid prepaid balance (card or USDT). Some offers bill by the minute and refund unused minutes when the instance is destroyed; others charge each started hour. The quote shows the billing rule and minimum charge. Current rates: <https://cloudgpu.app/pricing>.

## Links

- Website: <https://cloudgpu.app/rent-gpu>
- Pricing: <https://cloudgpu.app/pricing>
- GPU VRAM Calculator: <https://cloudgpu.app/gpu-vram-calculator>
- MCP Documentation: <https://cloudgpu.app/docs/mcp>
