# Open WebUI Setup

A Docker-based deployment of [Open WebUI](https://github.com/open-webui/open-webui) with Ollama integration for running local AI models.

## Overview

This setup provides a web-based chat interface for interacting with local AI models via Ollama. The configuration ensures proper communication between the Open WebUI container and the Ollama service running on the host machine.

## Prerequisites

- Docker and Docker Compose installed
- Ollama installed on your local machine
- At least 4GB of free disk space for AI models

## Quick Start

### 1. Install Ollama

First, install Ollama on your system:
```bash
# macOS
brew install ollama

# Or download from https://ollama.ai
```

### 2. Start Ollama Service

```bash
ollama serve
```

### 3. Pull an AI Model

```bash
# Install a recommended model (Llama 3.2 3B - efficient and capable)
ollama pull llama3.2:3b

# Or choose other models:
# ollama pull llama3.2:1b    # Smaller, faster
# ollama pull llama3.1:8b    # Larger, more capable
```

### 4. Start Open WebUI

```bash
docker-compose up -d
```

### 5. Access the Interface

Open your browser and navigate to: http://localhost:3000

## Configuration

The `docker-compose.yml` file is configured with:

- **Port mapping**: `3000:8080` (host:container)
- **Volume persistence**: Chat data stored in `open-webui` volume
- **Ollama connection**: `OLLAMA_BASE_URL=http://host.docker.internal:11434`
- **Host networking**: `host.docker.internal` mapping for container-to-host communication

## Available Commands

### Managing Ollama Models
```bash
# List installed models
ollama list

# Pull a new model
ollama pull <model-name>

# Remove a model
ollama rm <model-name>
```

### Managing Open WebUI
```bash
# Start the service
docker-compose up -d

# Stop the service
docker-compose down

# View logs
docker-compose logs -f

# Rebuild and restart
docker-compose down && docker-compose up -d
```

## Troubleshooting

### "No models available" Error

This usually indicates connection issues between Open WebUI and Ollama:

1. **Ensure Ollama is running**:
   ```bash
   ollama serve
   ```

2. **Verify Ollama API is accessible**:
   ```bash
   curl http://localhost:11434/api/tags
   ```

3. **Check if models are installed**:
   ```bash
   ollama list
   ```

4. **Restart Open WebUI**:
   ```bash
   docker-compose down && docker-compose up -d
   ```

### Connection Issues

If you're still experiencing connection problems:

1. **Alternative: Use host networking** (changes port to 8080):
   ```bash
   docker run -d --network=host \
     -v open-webui:/app/backend/data \
     -e OLLAMA_BASE_URL=http://127.0.0.1:11434 \
     --name open-webui --restart always \
     ghcr.io/open-webui/open-webui:main
   ```
   Then access at: http://localhost:8080

### Performance Optimization

- **For better performance**: Choose smaller models like `llama3.2:1b` or `llama3.2:3b`
- **For better quality**: Use larger models like `llama3.1:8b` (requires more RAM)
- **GPU acceleration**: If you have a compatible GPU, Ollama will automatically use it

## Model Recommendations

| Model | Size | RAM Required | Use Case |
|-------|------|--------------|----------|
| `llama3.2:1b` | ~1.3GB | 4GB | Fast responses, basic tasks |
| `llama3.2:3b` | ~2.0GB | 6GB | Balanced performance (recommended) |
| `llama3.1:8b` | ~4.7GB | 12GB | High quality responses |
| `codellama:7b` | ~3.8GB | 10GB | Code generation and analysis |

## Data Persistence

Chat conversations and settings are stored in the Docker volume `open-webui`. To backup your data:

```bash
# Create backup
docker run --rm -v open-webui:/data -v $(pwd):/backup alpine tar czf /backup/open-webui-backup.tar.gz /data

# Restore backup
docker run --rm -v open-webui:/data -v $(pwd):/backup alpine tar xzf /backup/open-webui-backup.tar.gz -C /
```

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project follows the licenses of its components:
- [Open WebUI License](https://github.com/open-webui/open-webui/blob/main/LICENSE)
- [Ollama License](https://github.com/ollama/ollama/blob/main/LICENSE)

## Resources

- [Open WebUI Documentation](https://docs.openwebui.com/)
- [Ollama Documentation](https://github.com/ollama/ollama/blob/main/README.md)
- [Open WebUI Discord Community](https://discord.gg/5rJgQTnV4s)