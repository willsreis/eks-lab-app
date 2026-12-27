# GitOps e OpenTelemetry no eks-lab-app

Este documento descreve as melhorias implementadas na branch `feat/2712` para instrumentação de observabilidade (OpenTelemetry) e entrega contínua declarativa (GitOps com ArgoCD).

## 1. Instrumentação OpenTelemetry

A API em FastAPI foi instrumentada usando o SDK oficial do OpenTelemetry:
- **Dependências adicionadas** (`api/requirements.txt`):
  - `opentelemetry-api`
  - `opentelemetry-sdk`
  - `opentelemetry-instrumentation-fastapi`
  - `opentelemetry-exporter-otlp-proto-http`
- **Configuração (`api/app/main.py`)**:
  - Inicialização automática do `TracerProvider` com o nome de serviço `eks-debug-api`.
  - Envio opcional de traces via OTLP (`OTEL_EXPORTER_OTLP_ENDPOINT`) para o coletor central (Grafana Alloy / OTel Collector).

## 2. GitOps com ArgoCD

Foi adicionado um manifesto de aplicação ArgoCD em `k8s/gitops/application.yaml`.
- **Repositório Alvo**: `https://github.com/willsreis/eks-lab-app.git`
- **Branch/Revisão**: `feat/2712`
- **Caminho Kustomize**: `k8s/overlays/dev`
- **Namespace de Destino**: `lab-dev`
- **Política de Sincronização**: Automatizada com `prune` e `selfHeal` habilitados.
