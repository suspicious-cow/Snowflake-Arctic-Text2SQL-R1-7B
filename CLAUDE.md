# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Docker deployment for Snowflake's Arctic Text2SQL model - a 7B parameter model that converts natural language questions to SQL queries. Uses vLLM for GPU-accelerated inference with an OpenAI-compatible REST API.

- Model: Snowflake/Arctic-Text2SQL-R1-7B (based on Qwen2.5-Coder-7B-Instruct)
- Benchmark accuracy: BIRD-dev 68.9%, Spider-test 88.8%
- HuggingFace: https://huggingface.co/Snowflake/Arctic-Text2SQL-R1-7B

## Commands

```bash
# Start server (downloads ~14GB model on first run)
docker compose up -d

# Stop server
docker compose down

# View logs
docker compose logs -f vllm

# Health check
curl http://localhost:8000/health

# Test GPU access
docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi
```

## API Usage

OpenAI-compatible completions endpoint on port 8000:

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

## Architecture

This is an infrastructure-as-code project with no custom application code:

- **docker-compose.yml**: vLLM service configuration (vllm/vllm-openai:v0.8.4 image, port 8000, single GPU with 90% memory utilization, 8192 max tokens)
- **.env**: HuggingFace token for model download (copy from .env.example)
- Model cache: `~/.cache/huggingface` (persistent across container restarts)

## Requirements

- NVIDIA GPU with 16GB+ VRAM (RTX 4090, RTX 5090, A100, or equivalent)
- NVIDIA Container Toolkit installed
- HuggingFace account and access token
