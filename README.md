# Hello FastAPI

A minimal FastAPI app returning Hello World HTML, managed with `uv` and containerized with Docker.

## Run Locally

```bash
uv run uvicorn main:app --reload
```

Visit `http://localhost:8000`.

## Deploy to Railway

### 1. Install Railway CLI

```bash
# macOS
brew install railway

# or cross-platform via npm
npm i -g @railway/cli

# or shell script (macOS/Linux/WSL)
bash <(curl -fsSL cli.new)
```

### 2. Login

```bash
railway login
```

### 3. Initialize a new project

```bash
railway init
```

This creates a new project on Railway and links it to the current directory.

Or link to an existing project:

```bash
railway link
```

### 4. Deploy

```bash
railway up
```

Railway detects the `Dockerfile` automatically, builds, and deploys.

### 5. Generate a domain

Go to your service in the [Railway dashboard](https://railway.com/dashboard), click **Settings > Networking > Generate Domain** to get a public URL.

Or via CLI:

```bash
railway domain
```

## Useful CLI Commands

```bash
railway status     # Check deployment status
railway logs       # View logs
railway up -d      # Deploy in detached mode (no log streaming)
railway down       # Tear down the deployment
```
