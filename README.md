# AI-Enabled-Digital-Twin-in-Agriculture

## Deployment

The repository includes a Vercel Python entry point at `api/index.py`. Set these Vercel environment variables before deploying:

- `HF_TOKEN`: token authorized for the gated Hugging Face model
- `HF_MODEL_REPO`: model repository name, if different from the default
- `FRONTEND_ORIGINS`: deployed frontend origin when the API is hosted separately
- `NEXT_PUBLIC_AI_API_URL`: leave unset for same-origin Vercel API routing, or set it to the public URL of a separate backend

The Vercel function is useful for routing and health checks, but the Torch/ResNet model download and cold-start inference may exceed Vercel function size, timeout, or memory limits. For production AI analysis, deploy the `backend` directory as a persistent Python service on Render, Railway, or a GPU-capable host and set `NEXT_PUBLIC_AI_API_URL` to that service URL.