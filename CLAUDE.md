# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

WeKnora is an LLM-powered document understanding and retrieval framework built with Go backend and Vue.js frontend. It implements RAG (Retrieval-Augmented Generation) for intelligent document Q&A with support for multiple storage backends, embedding models, and LLM services.

## Key Commands

### Development & Build
```bash
# Start all services (recommended)
make start-all
# Or use direct script
./scripts/start_all.sh

# Stop all services
make stop-all
# Or
./scripts/start_all.sh --stop

# Build Go application
make build

# Run tests
make test

# Format and lint code
make fmt
make lint

# Clean build artifacts
make clean

# Clean database (removes all data - use with caution)
make clean-db
```

### Docker Management
```bash
# Traditional docker compose (uses remote images)
make docker-run
make docker-stop

# Build custom images from source (本地构建镜像)
make build-images                # 构建所有镜像
make build-images-app           # 仅构建后端应用镜像
make build-images-docreader     # 仅构建文档解析服务镜像
make build-images-frontend      # 仅构建前端镜像
make clean-images              # 清理本地镜像

# 启动本地构建的镜像 (重要：使用 --no-pull 参数)
./scripts/start_all.sh --no-pull   # 使用本地镜像启动所有服务
./scripts/start_all.sh --stop      # 停止所有服务

# 完整的本地开发流程
make build-images              # 1. 构建本地镜像
./scripts/start_all.sh --stop  # 2. 停止现有服务
./scripts/start_all.sh --no-pull  # 3. 使用本地镜像启动
```

### Frontend Development
```bash
cd frontend/
npm run dev        # Development server
npm run build      # Production build
npm run type-check # TypeScript checking
```

## Architecture

The system follows a microservices architecture:

### Backend (Go)
- **Entry Point**: `cmd/server/main.go` - Main application server
- **Core Logic**: `internal/` - Business logic organized by domain
  - `handler/` - HTTP request handlers
  - `models/` - Data models and database entities
  - `application/` - Application services
  - `middleware/` - HTTP middleware
  - `stream/` - Streaming and real-time processing
  - `types/` - Type definitions
- **Services**: `services/docreader/` - Document parsing microservice
- **Configuration**: `config/` - YAML configuration files
- **Database**: `migrations/` - Database migration scripts

### Frontend (Vue.js)
- Built with Vue 3 + TypeScript + Vite
- UI framework: TDesign Vue Next
- State management: Pinia
- Key features: Document upload, knowledge base management, Q&A interface

### Storage & Infrastructure
- **Database**: PostgreSQL with pgvector for vector storage
- **Vector Search**: Supports PostgreSQL (pgvector) and Elasticsearch
- **File Storage**: Local filesystem, MinIO, or Tencent COS
- **Streaming**: Redis or in-memory for real-time processing
- **Models**: Ollama integration for local LLMs and embeddings

## Configuration

### Environment Setup
1. Copy `.env.example` to `.env`
2. Configure required variables:
   - `OLLAMA_BASE_URL` - Ollama service endpoint
   - `DB_*` - Database connection settings
   - `STORAGE_TYPE` - File storage backend (local/minio/cos)
   - `RETRIEVE_DRIVER` - Vector storage (postgres/elasticsearch_v7/elasticsearch_v8)

### Model Configuration
First-time setup uses Web UI at `http://localhost` for model configuration instead of environment variables. The system will redirect to initialization page automatically.

## Key Features

### Document Processing
- Supports PDF, Word, TXT, Markdown, and images (with OCR)
- Multimodal document understanding with VLM models
- Automatic text extraction and chunking

### Retrieval Methods  
- BM25 sparse retrieval
- Dense vector retrieval with embeddings
- GraphRAG for knowledge graph-enhanced retrieval
- Hybrid retrieve-rerank-generate pipelines

### LLM Integration
- Local models via Ollama
- External API services (OpenAI-compatible)
- Configurable prompt templates
- Multi-turn conversation support

### Deployment
- Docker Compose for full stack deployment
- Kubernetes-ready architecture  
- Support for local/cloud deployment
- Integrated observability with Jaeger tracing

## Local Development Workflow

### 本地镜像构建和启动 (推荐用于代码修改)

当你修改了代码并需要测试时，使用本地镜像构建：

```bash
# 1. 构建本地镜像 (根据需要选择)
make build-images              # 构建所有服务镜像
make build-images-app          # 仅构建后端 (修改Go代码后)
make build-images-docreader    # 仅构建文档解析服务 (修改Python代码后)
make build-images-frontend     # 仅构建前端 (修改Vue代码后)

# 2. 重启服务使用本地镜像
./scripts/start_all.sh --stop && ./scripts/start_all.sh --no-pull

# 3. 查看日志调试
docker logs WeKnora-app -f        # 后端日志
docker logs WeKnora-docreader -f  # 文档解析日志
docker logs WeKnora-frontend -f   # 前端日志
```

### 快速开发模式 (使用远程镜像)

如果没有修改代码，直接使用远程镜像：

```bash
# 快速启动 (使用远程镜像)
./scripts/start_all.sh

# 停止服务
./scripts/start_all.sh --stop
```

### 通用开发流程

1. **Environment Setup**: Configure `.env` file and start services
2. **Database**: Migrations run automatically, use `make clean-db` to reset
3. **Code Changes**: Backend/docreader changes require rebuild, frontend supports hot reload
4. **Testing**: Run `make test` for Go tests, frontend tests via npm
5. **Local Testing**: Use local images with `--no-pull` flag after building

## API Access

- Backend API: `http://localhost:8080`
- Web UI: `http://localhost:9527` (configurable via `FRONTEND_PORT` in .env)
- Jaeger Tracing: `http://localhost:16686`

Detailed API documentation available at `./docs/API.md`