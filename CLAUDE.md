# CyberQueryAI

A cybersecurity assistant that runs on local [Ollama](https://ollama.com/) models: chat, code generation, code explanation and exploit search.
FastAPI backend with a Next.js frontend, exported as static files and served by the backend. It's for authorized testing and learning, so keep the existing warnings in the interface.

The server extends `TemplateServer` from [python-template-server](https://github.com/javidahmed64592/python-template-server), which provides configuration, middleware, rate limiting, logging and static files. Change shared behaviour there, then run `uv lock --upgrade-package python-template-server` here.

## Layout

- `cyber_query_ai/server.py` - `CyberQueryAIServer`: sets up the chatbot from the configuration
- `cyber_query_ai/chatbot.py` - Prompt templates, which ask the model to answer in JSON
- `cyber_query_ai/rag.py` - Finds relevant tool documentation and adds it to prompts
- `cyber_query_ai/helpers.py` - Repairs the model's JSON and removes HTML
- `cyber_query_ai/routers/chatbot_router.py` - `/api/chatbot/model/chat`, `/code/generate`, `/code/explain` and `/exploit/search`
- `cyber-query-ai-frontend/src/app/` - A page for each feature
- `cyber-query-ai-frontend/src/lib/sanitization.ts` - Cleans input and output, and flags dangerous commands
- `configuration/config.json` - The chat and embedding models, alongside the template's settings

## Rules That Are Easy to Break

- **It's meant to run locally, not on a server.** There is no login, and `docker-compose.yml` publishes its port, and Ollama's, on every network interface. It isn't behind rocket-auth-server like the other sites.
- **Model calls block,** so run them with `run_in_threadpool()`.
- **Model output isn't reliable JSON.** Pass it through `clean_json_response()` and check the keys before using it.
- **Never show model output without `sanitizeOutput()`,** and keep `sanitize_text()` on prompts.
- **Documentation search needs `rag_data/*.txt`.** Only `tools.json`, which describes those files, is in the repository. Without them, nothing is added to prompts.
- **The rate limit is 10 requests a minute,** lower than the other sites because model calls are slow.

## Commands

```sh
uv sync --all-extras             # Install dependencies
uv run cyber-query-ai            # Start the server on http://localhost:8000
uv run -m pytest                 # Run tests with coverage (minimum 80%)
uv run -m ty check .             # Type checking
uv run -m ruff check .           # Linting
uv run -m ruff format .          # Formatting

# Frontend, from cyber-query-ai-frontend/
npm ci                           # Install dependencies
npm run dev                      # Start on http://localhost:3000, with /api sent to the backend in ../.env
npm run quality                  # Type checking, linting and formatting
npm run test:coverage            # Run tests with coverage

# Docker: use --profile gpu with an NVIDIA GPU, or --profile cpu without
docker compose --profile cpu up --build -d
docker compose --profile cpu down
```

Outside Docker, Ollama must be running with the models in `config.json`: `ollama pull mistral && ollama pull bge-m3`. Tests don't need it.

## Conventions

- Docstrings on everything, with `:param type name:` fields. Type hints everywhere.
- Endpoints return a subclass of `BaseResponse` (`message` and `timestamp`) and are registered with `add_route(..., limited=True)`. Errors are raised as `HTTPException`.
- Keep `src/lib/types.ts` in step with `models.py`.
- The version must match in `pyproject.toml`, `uv.lock` and the frontend's `package.json`. Merging a new version to `main` publishes a release and a Docker image.
