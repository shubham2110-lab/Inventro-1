# Inventro

**Team project · Django inventory management · Docker · Kubernetes**

Inventro is a cloud-native inventory management application built to help small and medium-sized teams manage stock without relying on spreadsheets. It combines inventory and cart workflows with role-based access, dashboards, persistent storage, and containerized deployment.

> This account hosts a fork of the team project. See the [original repository](https://github.com/terryluan12/Inventro) and the project history for the complete team context. My contributions focused on cloud deployment and orchestration, inventory and authentication flows, and deployment configuration.

## At a glance

- **Inventory:** Create, update, search, categorize, and track stock, including location and SKU details.
- **Access control:** Django authentication and Admin, Manager, and Staff roles.
- **Workflow:** Carts and stock requests, dashboards, and inventory analytics.
- **Deployment:** Docker and Docker Compose for development; Kubernetes manifests for deployment, with PostgreSQL persistence and scheduled backup configuration.
- **API:** Django REST Framework endpoints for inventory and related workflows.

## Architecture

The web application is built with Django and Django REST Framework, with PostgreSQL as the persistent data store. Docker packages the app and database for local development; Kubernetes manifests describe the cloud deployment and supporting resources.

![Inventro Kubernetes deployment architecture](assets/images/kubernetes_diagram.png)

The repository also includes an [entity relationship diagram](assets/images/entity_relationships.png) and user-interface screenshots under [`assets/images/user_guide`](assets/images/user_guide).

## Run locally

### Prerequisites

- Git
- Docker with Docker Compose

### Setup

```bash
git clone https://github.com/shubham2110-lab/Inventro-1.git
cd Inventro-1
cp .env.example .env
```

Review `.env` before starting. Replace all example credentials and secret values with unique local values; never reuse development defaults in a deployed environment. Then start the development services:

```bash
docker compose -f compose.dev.yaml up --build
```

The application is served at [http://localhost:8000](http://localhost:8000). The compose file starts PostgreSQL and the Django web service. See [`compose.dev.yaml`](compose.dev.yaml), [`Dockerfile`](Dockerfile), and [`entrypoint.sh`](entrypoint.sh) for implementation details.

## Tests and delivery

The project documentation describes running the Django test suite with `pytest` in the web container or an activated virtual environment. The GitHub Actions workflow [`Build and Deploy to DOKS`](.github/workflows/deploy.yaml) is a deployment workflow for pushes to `main`; it builds and deploys to DigitalOcean Kubernetes. It should not be read as a standalone test/CI workflow.

Kubernetes deployment manifests and helper scripts are in [`k8s/`](k8s/). Deployment requires your own configured cluster and credentials; cloud secrets are intentionally not included here.

## Known limitations

- The repository documents a previous DigitalOcean Kubernetes deployment, but does not publish a current live demo URL.
- Cloud deployment requires project-specific credentials and infrastructure.
- This is a collaborative academic project; features and infrastructure should be reviewed and configured before production use.

## Contributors and attribution

Inventro was developed as a team project. See the [original project repository](https://github.com/terryluan12/Inventro) and its history for full team attribution. My work centered on Kubernetes/cloud deployment, inventory CRUD, authentication flows, and configuration/secrets integration.
