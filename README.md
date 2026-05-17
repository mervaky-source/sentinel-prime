# from pydantic_settings import BaseSettings
from pydantic import Field

class Config(BaseSettings):
    environment: str = Field(default="development")
    debug: bool = Field(default=True)
    api_host: str = "0.0.0.0"
    api_port: int = 8000
    enable_monitoring: bool = True
    enable_gpu: bool = True
    log_level: str = "DEBUG"
        import asyncio
from abc import ABC, abstractmethod
from enum import Enum
from dataclasses import dataclass
from datetime import datetime
from loguru import logger

class PhaseStatus(str, Enum):
    IDLE = "idle"
    RUNNING = "running"
    ERROR = "error"

@dataclass
class PhaseMetrics:
    executions: int = 0
    errors: int = 0
    total_time: float = 0.0

class Phase(ABC):
    def __init__(self, name: str, priority: int = 0):
        self.name = name
        self.priority = priority
        self.status = PhaseStatus.IDLE
        self.metrics = PhaseMetrics()
    
    @abstractmethod
    async def execute(self):
        pass
    
    async def start(self):
        self.status = PhaseStatus.RUNNING
        logger.info(f"📋 {self.name} started")
    
    def get_status(self):
        return {"name": self.name, "status": self.status.value}

class PhaseManager:
    def __init__(self):
        self.phases = {}
    
    def register(self, phase):
        self.phases[phase.name] = phase
    
    async def start_all(self):
        for phase in self.phases.values():
            await phase.start()
    
    def get_status(self):
        return {name: p.get_status() for name, p in self.phases.items()}
from loguru import logger
from .config import Config
from .phase import PhaseManager

class SystemCore:
    def __init__(self, config: Config):
        self.config = config
        self.phase_manager = PhaseManager()
        logger.info("✅ SystemCore initialized")
    
    async def boot(self):
        logger.info("🚀 System booting...")
        await self.phase_manager.start_all()
    
    def get_status(self):
        return self.phase_manager.get_status()
"""System phases modules"""
import asyncio
import psutil
from loguru import logger
from ..core.phase import Phase

class CPUMonitorPhase(Phase):
    """CPU monitoring phase"""
    
    async def execute(self):
        """Monitor CPU metrics"""
        try:
            cpu_percent = psutil.cpu_percent(interval=0.1)
            cpu_count = psutil.cpu_count()
            per_cpu = psutil.cpu_percent(interval=0.1, percpu=True)
            
            logger.debug(f"💻 CPU: {cpu_percent}% | Cores: {cpu_count} | Per-core: {per_cpu}")
            await asyncio.sleep(5)
        except Exception as e:
            logger.error(f"❌ CPU monitor error: {e}")

class RAMMonitorPhase(Phase):
    """RAM monitoring phase"""
    
    async def execute(self):
        """Monitor RAM metrics"""
        try:
            ram = psutil.virtual_memory()
            logger.debug(f"🧠 RAM: {ram.percent}% | Used: {ram.used / (1024**3):.2f}GB / {ram.total / (1024**3):.2f}GB")
            await asyncio.sleep(5)
        except Exception as e:
            logger.error(f"❌ RAM monitor error: {e}")

class GPUMonitorPhase(Phase):
    """GPU monitoring phase"""
    
    async def execute(self):
        """Monitor GPU metrics"""
        try:
            import GPUtil
            gpus = GPUtil.getGPUs()
            for gpu in gpus:
                logger.debug(f"🎮 GPU {gpu.id}: {gpu.load*100:.1f}% | Memory: {gpu.memoryUsed}MB / {gpu.memoryTotal}MB")
            await asyncio.sleep(5)
        except Exception as e:
            logger.debug(f"⚠️ GPU monitor: {e}")
import asyncio
from loguru import logger
from ..core.phase import Phase

class ContextualAnalysisPhase(Phase):
    """Contextual analysis and reasoning phase"""
    
    async def execute(self):
        """Analyze current system context"""
        logger.debug("🧠 ContextualAnalysisPhase executing...")
        await asyncio.sleep(3)

class SemanticReasoningPhase(Phase):
    """Semantic reasoning phase"""
    
    async def execute(self):
        """Perform semantic reasoning"""
        logger.debug("📊 SemanticReasoningPhase executing...")
        await asyncio.sleep(2)
import asyncio
from loguru import logger
from ..core.phase import Phase

class WorkflowEnginePhase(Phase):
    """Workflow engine execution phase"""
    
    async def execute(self):
        """Execute automation workflows"""
        logger.debug("⚙️ WorkflowEnginePhase executing...")
        await asyncio.sleep(2)

class TriggerMonitorPhase(Phase):
    """Trigger monitoring phase"""
    
    async def execute(self):
        """Monitor automation triggers"""
        logger.debug("🔔 TriggerMonitorPhase executing...")
        await asyncio.sleep(1)
"""API module"""
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from loguru import logger

def create_app(system_core=None):
    """Create FastAPI application"""
    
    app = FastAPI(
        title="SENTINEL PRIME",
        description="Windows System Automation Engine",
        version="1.0.0"
    )
    
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["*"],
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )
    
    app.state.system = system_core
    
    logger.info("✅ FastAPI application configured")
    return app
"""API routes"""
from fastapi import APIRouter
from datetime import datetime

router = APIRouter()

@router.get("/health")
async def health_check():
    """Health check endpoint"""
    return {
        "status": "ok",
        "timestamp": datetime.now().isoformat(),
        "service": "SENTINEL PRIME"
    }

@router.get("/ping")
async def ping():
    """Ping endpoint"""
    return {"pong": True}
from fastapi import APIRouter, Request

router = APIRouter()

@router.get("/system/status")
async def get_system_status(request: Request):
    """Get system status"""
    system = request.app.state.system
    if not system:
        return {"error": "System not initialized"}
    return system.get_status()

@router.get("/system/phases")
async def get_phases_status(request: Request):
    """Get all phases status"""
    system = request.app.state.system
    if not system:
        return {"error": "System not initialized"}
    return system.phase_manager.get_status()
#!/usr/bin/env python3
import asyncio
import sys
from pathlib import Path
from loguru import logger

sys.path.insert(0, str(Path(__file__).parent))

from core.system import SystemCore
from core.config import Config
from api.server import create_app

async def main():
    logger.info("🚀 SENTINEL PRIME Starting...")
    config = Config()
    system = SystemCore(config)
    await system.boot()
    logger.info("✅ System Ready!")

if __name__ == "__main__":
    asyncio.run(main())
ENVIRONMENT=development
DEBUG=true
API_HOST=0.0.0.0
API_PORT=8000
API_WORKERS=4
POSTGRES_URL=postgresql://user:password@localhost/sentinel
REDIS_URL=redis://localhost:6379
ENABLE_MONITORING=true
MONITORING_INTERVAL=5
ENABLE_GPU=true
GPU_MEMORY_FRACTION=0.8
ENABLE_TRADING=false
TRADING_PAPER_MODE=true
LOG_LEVEL=INFO
LOG_FILE=logs/sentinel-prime.log
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg
venv/
ENV/
env/
.env
.env.local
.env.*.local
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store
logs/
*.log
data/
*.db
*.sqlite
.pytest_cache/
.coverage
htmlcov/
version: '3.9'

services:
  postgres:
    image: postgres:15-alpine
    container_name: sentinel-postgres
    environment:
      POSTGRES_USER: sentinel
      POSTGRES_PASSWORD: sentinel_pass
      POSTGRES_DB: sentinel_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    container_name: sentinel-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  backend:
    build: .
    container_name: sentinel-backend
    environment:
      POSTGRES_URL: postgresql://sentinel:sentinel_pass@postgres/sentinel_db
      REDIS_URL: redis://redis:6379
    ports:
      - "8000:8000"
    depends_on:
      - postgres
      - redis

volumes:
  postgres_data:
  redis_data:
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y gcc postgresql-client && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --upgrade pip && pip install -r requirements.txt

COPY backend ./backend
RUN mkdir -p logs data config

CMD ["python", "backend/main.py"]
{
  "name": "sentinel-prime",
  "version": "1.0.0",
  "description": "Windows System Automation Engine",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "axios": "^1.6.0"
  }
}
# SENTINEL PRIME - Architecture Documentation

## System Overview

SENTINEL PRIME is a Windows system automation engine with modular phase-based architecture.

## Core Concepts

### Phase System
- Each feature is a "Phase"
- Phases run asynchronously
- Priority-based execution
- Isolated error handling

### Layers
1. **Core** - System orchestration
2. **Phases** - Feature implementations
3. **API** - REST endpoints
4. **Data** - PostgreSQL, Redis

## Phase Types
- System Boot
- Resource Monitoring (CPU, RAM, GPU)
- AI Reasoning
- Automation Workflows

## Deployment
- Docker Compose (recommended)
- Windows native (direct Python)
- Cloud ready (Kubernetes-compatible)

## API Endpoints
- GET `/api/health` - Health check
- GET `/api/system/status` - System status
- GET `/api/system/phases` - Phases status
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: |
          pip install -r requirements.txt
          pip install pytest
      - run: pytest tests/ -v

  build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker
        run: docker build -t sentinel-prime:latest .
Write-Host "SENTINEL PRIME - Windows Setup" -ForegroundColor Cyan

# Check Python
python --version
if ($LASTEXITCODE -ne 0) {
    Write-Host "Python gerekli!" -ForegroundColor Red
    exit 1
}

# Create directories
New-Item -ItemType Directory -Force -Path "logs" > $null
New-Item -ItemType Directory -Force -Path "data" > $null

# Virtual env
python -m venv venv
& ".\venv\Scripts\Activate.ps1"

# Install
pip install --upgrade pip
pip install -r requirements.txt

# Copy env
if (-not (Test-Path ".env")) {
    Copy-Item ".env.example" ".env"
}

Write-Host "Setup Complete!" -ForegroundColor Green
