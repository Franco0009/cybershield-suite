# 🛡️ CyberShield Suite
**Plataforma integral de ciberseguridad (SIEM + SOAR + IDS)**  
Autor: **the franco**  
Repositorio: [GitHub.com/Franco0009/cybershield-suite](https://github.com/Franco0009/cybershield-suite)

## 🚀 Descripción
CyberShield Suite es una plataforma modular para:
- Monitorear tráfico y endpoints.
- Detectar intrusiones y vulnerabilidades.
- Centralizar logs y eventos.
- Automatizar respuestas de defensa activa.
- Visualizar y administrar la seguridad en tiempo real.

## ⚙️ Componentes
| Módulo | Descripción |
|--------|-------------|
| `backend/` | API principal (FastAPI + PostgreSQL + Redis + Elasticsearch) |
| `agents/` | Agentes Go para Windows y Linux |
| `frontend/` | Dashboard React |
| `infra/` | Docker Compose, certificados TLS y configuración de red |
| `docs/` | Guías técnicas y documentación |

## 🧱 Instalación rápida
```bash
git clone https://github.com/Franco0009/cybershield-suite.git
cd cybershield-suite
cp .env.example .env
docker-compose up -d
