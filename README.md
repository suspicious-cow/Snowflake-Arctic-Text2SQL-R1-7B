# Arctic-Text2SQL-R1-7B Docker Deployment

Run Snowflake's Text-to-SQL model locally with one command. Give it a database schema and a question in plain English, get back a SQL query.

**Model:** [Snowflake/Arctic-Text2SQL-R1-7B](https://huggingface.co/Snowflake/Arctic-Text2SQL-R1-7B) | **Accuracy:** 68.9% BIRD-dev, 88.8% Spider-test | **License:** Apache 2.0

## Requirements

- NVIDIA GPU with **16GB+ VRAM** (RTX 4090, RTX 5090, A100, or similar)
- Docker with [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)
- [HuggingFace account](https://huggingface.co/join) (free)

## Setup (5 minutes)

### 1. Clone and configure

```bash
git clone https://github.com/suspicious-cow/Snowflake-Arctic-Text2SQL-R1-7B.git
cd Snowflake-Arctic-Text2SQL-R1-7B
cp .env.example .env
```

Edit `.env` and paste your [HuggingFace token](https://huggingface.co/settings/tokens):
```
HF_TOKEN=hf_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 2. Start the server

```bash
docker compose up -d
```

### 3. Wait for model to load

```bash
docker compose logs -f vllm
```

First run downloads ~14GB. You'll see this when it's ready:
```
INFO:     Uvicorn running on http://0.0.0.0:8000
```

Press `Ctrl+C` to exit logs (server keeps running).

### 4. Test it

```bash
curl http://localhost:8000/health
```

Should return: `{"status":"healthy"}`

## Usage

### Basic example

```bash
curl http://localhost:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Snowflake/Arctic-Text2SQL-R1-7B",
    "prompt": "-- Table: users (id, name, email)\n-- Question: Find all users with gmail accounts\nSELECT",
    "max_tokens": 100,
    "temperature": 0
  }'
```

### Multi-table example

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

### Python example

```python
import requests

response = requests.post(
    "http://localhost:8000/v1/completions",
    json={
        "model": "Snowflake/Arctic-Text2SQL-R1-7B",
        "prompt": "-- Table: products (id, name, price, category)\n-- Question: What's the average price per category?\nSELECT",
        "max_tokens": 100,
        "temperature": 0
    }
)

sql = "SELECT" + response.json()["choices"][0]["text"]
print(sql)
```

## Prompt format

The model expects this format:
```
-- Table: table_name (column1, column2, ...)
-- Question: Your question in plain English
SELECT
```

For multiple tables:
```
-- Tables:
-- table1 (column1, column2, ...)
-- table2 (column1, column2, ...)
-- Question: Your question in plain English
SELECT
```

## Commands

| Command | Description |
|---------|-------------|
| `docker compose up -d` | Start server |
| `docker compose down` | Stop server |
| `docker compose logs -f vllm` | View logs |
| `docker compose restart vllm` | Restart server |

## Troubleshooting

**"CUDA out of memory"** — Your GPU has less than 16GB VRAM. This model won't run on RTX 4070/4080 (12GB).

**Container exits immediately** — Check GPU access: `docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi`

**"401 Unauthorized" during download** — Your HuggingFace token is invalid. Get a new one from [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).

**Slow first startup** — Normal. The model (~14GB) downloads once and caches to `~/.cache/huggingface`.

## Resources

- [Model Card](https://huggingface.co/Snowflake/Arctic-Text2SQL-R1-7B)
- [vLLM Docs](https://docs.vllm.ai/)
- [NVIDIA Container Toolkit Setup](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)
