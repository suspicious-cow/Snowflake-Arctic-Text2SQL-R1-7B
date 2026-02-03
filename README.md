# Arctic-Text2SQL-R1-7B Docker Deployment

Deploy Snowflake's Arctic Text2SQL model locally using vLLM and Docker.

## About the Model

**[Snowflake/Arctic-Text2SQL-R1-7B](https://huggingface.co/Snowflake/Arctic-Text2SQL-R1-7B)** converts natural language questions into SQL queries.

| Metric | Score |
|--------|-------|
| BIRD-dev accuracy | 68.9% |
| Spider-test accuracy | 88.8% |

- **Parameters:** 7B
- **Base model:** Qwen2.5-Coder-7B-Instruct
- **License:** Apache 2.0

## Prerequisites

- **Docker** with [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)
- **GPU** with **16GB+ VRAM** (RTX 4090, RTX 5090, A100, etc.) - model requires ~14GB
- **HuggingFace account** with access token

## Quick Start

1. **Clone this repository**
   ```bash
   git clone <repo-url>
   cd Snowflake-Arctic-Text2SQL-R1-7B
   ```

2. **Create your `.env` file**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and add your [HuggingFace token](https://huggingface.co/settings/tokens).

3. **Start the server**
   ```bash
   docker compose up -d
   ```

4. **Verify it's running**
   ```bash
   docker compose logs -f vllm
   ```
   Wait for the model to load (first run downloads ~14GB).

5. **Test the API**
   ```bash
   curl http://localhost:8000/health
   ```

## API Usage

The server exposes an OpenAI-compatible API on port 8000.

### Basic Completion

```bash
curl http://localhost:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Snowflake/Arctic-Text2SQL-R1-7B",
    "prompt": "-- Table: users (id, name, email)\n-- Question: Find all users with gmail accounts\nSELECT",
    "max_tokens": 100
  }'
```

### Example with Schema

```bash
curl http://localhost:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Snowflake/Arctic-Text2SQL-R1-7B",
    "prompt": "-- Tables:\n-- orders (id, user_id, total, created_at)\n-- users (id, name, country)\n-- Question: What is the total revenue by country?\nSELECT",
    "max_tokens": 150,
    "temperature": 0
  }'
```

## Commands

| Command | Description |
|---------|-------------|
| `docker compose up -d` | Start the server |
| `docker compose down` | Stop the server |
| `docker compose logs -f vllm` | View logs |
| `docker ps` | Check container status |

## Troubleshooting

### Container won't start
- Ensure NVIDIA Container Toolkit is installed: `nvidia-smi` should work
- Check Docker has GPU access: `docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi`

### Out of memory
- The model requires **16GB+ VRAM** (14GB for weights + KV cache)
- GPUs with 12GB (RTX 4070/4080) will NOT work with this model
- Use RTX 4090, RTX 5090, A100, or cloud GPUs instead

### Model download fails
- Verify your HuggingFace token is valid
- Ensure you have internet access from the container

### Slow first startup
- Initial run downloads the model (~14GB)
- Subsequent starts use cached model from `~/.cache/huggingface`

## Resources

- [Model on HuggingFace](https://huggingface.co/Snowflake/Arctic-Text2SQL-R1-7B)
- [vLLM Documentation](https://docs.vllm.ai/)
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)
