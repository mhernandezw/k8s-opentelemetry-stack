# Cloud-Native OpenTelemetry Observability Stack on Kubernetes

![Kubernetes](https://img.shields.io/badge/Kubernetes-MicroK8s%20%7C%20K3s-326CE5?logo=kubernetes&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Collector%20Contrib-425CC7?logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-v3%20OTLP-E6522C?logo=prometheus&logoColor=white)
![Grafana Loki](https://img.shields.io/badge/Loki-v3%20TSDB-F46800?logo=grafana&logoColor=white)
![Grafana Tempo](https://img.shields.io/badge/Tempo-Distributed%20Tracing-F46800?logo=grafana&logoColor=white)
![NetworkPolicy](https://img.shields.io/badge/Security-Zero--Trust%20NetworkPolicy-2E8B57)

Arquitectura de observabilidad **Full-Stack (Métricas, Logs y Trazas)** basada 100% en estándares **OpenTelemetry (OTLP)** y diseñada para clústeres **Kubernetes de recursos optimizados / Edge Computing** (MicroK8s, K3s, bare-metal), integrándose con una instancia existente de **Grafana** y agentes de IA mediante **Model Context Protocol (MCP)**.

> *English summary available at the bottom of this document.*

---

## Por qué esta arquitectura (Decisiones de Ingeniería)

Los despliegues tradicionales basados en `kube-prometheus-stack` + `promtail` + operadores consumen entre **2,5 y 4 GiB de RAM**, despliegan instancias duplicadas de Grafana y multiplican los agentes por nodo. Esta arquitectura resuelve el mismo problema de observabilidad 360° con **< 800 MiB de RAM**, aplicando principios Cloud-Native modernos:

1. **Agente único (`OpenTelemetry Collector`):** Un único pipeline recolecta métricas físicas del host (`hostmetrics`), métricas de contenedores/pods (`kubeletstats`), logs de `/var/log/pods` (`filelog`, eliminando Promtail/FluentBit) y tráfico **OTLP** (`gRPC :4317` / `HTTP :4318`) de microservicios, enriqueciendo todo automáticamente con metadatos de Kubernetes (`k8sattributes`).
2. **Ingesta 100% OTLP nativa extremo a extremo:**
   - **Prometheus v3** recibe métricas directamente por `OTLP/HTTP` (`--web.enable-otlp-receiver`), sin necesidad de exponer *exporters* intermedios.
   - **Grafana Loki v3** utiliza el esquema `TSDB v13` con *Structured Metadata* sobre su endpoint nativo `/otlp`.
   - **Grafana Tempo v2** almacena trazas distribuidas recibidas por `OTLP/gRPC` permitiendo correlación *Traces ↔ Logs ↔ Metrics* en Grafana.
3. **Seguridad Zero-Trust (`NetworkPolicies` + Hardening):**
   - Política `default-deny-ingress` a nivel de namespace (compatible con Calico / Cilium).
   - Reglas explícitas de mínimo privilegio: solo el pod de Grafana autorizado puede consultar los puertos `9090`, `3100` y `3200`.
   - Contenedores sin privilegios (`runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `seccompProfile: RuntimeDefault`) en todos los motores de almacenamiento.
4. **Control estricto de costes y almacenamiento:** Ejecución en modo monolítico (`SingleBinary`), estrategia `Recreate` para volúmenes `ReadWriteOnce`, `memory_limiter` en el Collector y `compactor` con políticas automáticas de retención (`30d` métricas / `14d` logs y trazas).
5. **AI-Ready (Grafana MCP):** Preparado para exponer métricas PromQL, logs LogQL y trazas TraceQL de forma segura (solo lectura) a agentes autónomos de IA (p. ej. **n8n** / LLMs) mediante el servidor oficial `grafana/mcp-grafana`.

---

## Diagrama de Arquitectura

```mermaid
flowchart LR
    subgraph Cluster["Kubernetes Cluster"]
        subgraph Workloads["Workloads & AI Agents"]
            Apps["Microservices / Workflows\n(OTLP SDK)"]
            Logs["Container Logs\n(/var/log/pods)"]
            Kubelet["Node & Kubelet Stats\n(:10250 / hostfs)"]
        end

        subgraph OTelNS["Namespace: opentelemetry (Zero-Trust NetworkPolicy)"]
            Collector["OpenTelemetry Collector\n(memory_limiter + k8sattributes + batch)"]
            Prom[("Prometheus v3\nMetrics · 30d")]
            Loki[("Grafana Loki v3\nLogs · TSDB v13 · 14d")]
            Tempo[("Grafana Tempo v2\nTraces · 14d")]
        end

        subgraph MonNS["Namespace: monitoring"]
            Grafana["Grafana\n(Unified Visualization)"]
            MCP["mcp-grafana\n(Read-Only AI Tooling)"]
        end
    end

    Apps -->|"OTLP :4317 / :4318"| Collector
    Logs -->|"filelog"| Collector
    Kubelet -->|"hostmetrics / kubeletstats"| Collector

    Collector -->|"OTLP/HTTP"| Prom
    Collector -->|"OTLP/HTTP"| Loki
    Collector -->|"OTLP/gRPC"| Tempo

    Grafana --> Prom
    Grafana --> Loki
    Grafana --> Tempo
    MCP -.->|"PromQL / LogQL / TraceQL"| Grafana
```

---

## Estructura del Repositorio

```text
.
├── k8s/
│   ├── 00-namespace.yaml          # Namespace declarativo
│   ├── 01-networkpolicy.yaml      # Aislamiento de red Zero-Trust (Calico/Cilium)
│   ├── 10-prometheus.yaml         # PVC + ConfigMap + Deployment + Service (Prometheus v3 LTS)
│   ├── 20-loki.yaml               # PVC + ConfigMap + Deployment + Service (Loki v3 SingleBinary)
│   ├── 30-tempo.yaml              # PVC + ConfigMap + Deployment + Service (Tempo v2 SingleBinary)
│   ├── 40-otel-collector.yaml     # RBAC (least privilege) + Pipelines OTel + Deployment + Service
│   └── kustomization.yaml         # Orquestación declarativa con Kustomize
└── README.md
```

---

## Despliegue Rápido

### Requisitos previos
- Clúster Kubernetes (`1.28+`: MicroK8s, K3s, EKS, GKE o kubeadm) con un `StorageClass` por defecto y CNI con soporte de `NetworkPolicy` (p. ej. Calico o Cilium).
- Instancia existente de **Grafana** (por defecto esperada en el namespace `monitoring` con label `app=grafana`; ajustable en `k8s/01-networkpolicy.yaml`).

### 1. Validar y aplicar con Kustomize

```bash
# Validación previa contra el API Server
kubectl apply -k k8s/ --dry-run=server

# Despliegue completo
kubectl apply -k k8s/

# Comprobar estado de los pods y servicios
kubectl get pods,svc,pvc,networkpolicy -n opentelemetry
```

### 2. Configurar Datasources en Grafana

| Tipo | URL interna de Kubernetes | Notas |
|---|---|---|
| **Prometheus** | `http://prometheus.opentelemetry.svc.cluster.local:9090` | Métricas de nodo, pods, contenedores y apps |
| **Loki** | `http://loki.opentelemetry.svc.cluster.local:3100` | Logs estructurados OTLP con etiquetas `k8s.*` |
| **Tempo** | `http://tempo.opentelemetry.svc.cluster.local:3200` | Trazas distribuidas (vincular *Trace to Logs* con Loki) |

### 3. Instrumentar aplicaciones con OpenTelemetry

Apunta cualquier SDK estándar de OpenTelemetry (Go, Python, Node.js, Java, .NET o n8n) a las variables estándar:

```yaml
env:
  - name: OTEL_SERVICE_NAME
    value: "my-service"
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: "http://otel-collector.opentelemetry.svc.cluster.local:4317"
```

---

## Presupuesto de Recursos

| Componente | CPU Request / Limit | RAM Request / Limit | Retención / Disco |
|---|---|---|---|
| `otel-collector` | `50m` / `300m` | `128Mi` / `384Mi` | Stateless |
| `prometheus` | `50m` / `400m` | `256Mi` / `768Mi` | `30d` / `8GB` TSDB cap |
| `loki` | `50m` / `300m` | `128Mi` / `512Mi` | `14d` (`compactor` activo) |
| `tempo` | `30m` / `250m` | `96Mi` / `384Mi` | `14d` (`compactor` activo) |
| **Total Stack** | **`180m` / `1250m`** | **`608Mi` / `2048Mi`** | **Acotado por PVC y TTL** |

---

## English Summary

This repository showcases a production-grade, **resource-efficient OpenTelemetry Observability Stack** for Kubernetes (MicroK8s / K3s / bare-metal). Instead of deploying heavy operator bundles and duplicate agents, it leverages a single **OpenTelemetry Collector** pipeline (`hostmetrics`, `kubeletstats`, agentless `filelog`, and `k8sattributes`) pushing 100% native **OTLP** signals into **Prometheus v3**, **Grafana Loki v3 (TSDB v13)**, and **Grafana Tempo v2**, secured with **Zero-Trust NetworkPolicies** (`default-deny-ingress`), non-root container contexts, automated storage retention compactors, and **Model Context Protocol (MCP)** compatibility for AI-assisted SRE workflows.
