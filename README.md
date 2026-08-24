# Plataforma de observabilidade

Stack local para receber métricas, logs e traces via OpenTelemetry e consultá-los
no Grafana.

## Fluxo

```text
Aplicação FastAPI (outro repositório)
  -> OTLP gRPC :4317 ou OTLP HTTP :4318
  -> OpenTelemetry Collector
       -> métricas -> endpoint Prometheus :8889 -> scrape pelo Prometheus
       -> logs     -> Loki via OTLP/HTTP
       -> traces   -> Tempo via OTLP/gRPC
  -> Grafana consulta Prometheus, Loki e Tempo
```

## Requisitos

- Docker Desktop ou Docker Engine
- Docker Compose v2

## Executar

Opcionalmente, copie `.env.example` para `.env` e altere a senha do Grafana.
Sem um arquivo `.env`, o Compose usa `admin` / `admin` apenas para desenvolvimento.

```powershell
docker compose config
docker compose up -d
docker compose ps
```

Acessos locais:

| Componente | Endereço |
| --- | --- |
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Loki readiness | http://localhost:3100/ready |
| Tempo | http://localhost:3200/ready |
| Collector health | http://localhost:13133 |
| OTLP/gRPC | `localhost:4317` |
| OTLP/HTTP | `http://localhost:4318` |

## Integração da aplicação externa

Quando a FastAPI roda diretamente na máquina:

```env
OTEL_SERVICE_NAME=minha-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=development,service.version=0.1.0
```

Quando a aplicação roda em outro container, `localhost` aponta para o próprio
container. Nesse caso, conecte-a à rede do Compose e use
`http://otel-collector:4317`, ou use `host.docker.internal:4317` no Docker
Desktop.

## Operações úteis

```powershell
docker compose logs -f otel-collector
docker compose restart otel-collector
docker compose down
```

`docker compose down` preserva os volumes. A opção `-v` também apaga os dados
locais de métricas, logs, traces e Grafana.

## Escopo

Esta configuração usa armazenamento local, autenticação desabilitada no Loki e
conexões internas sem TLS. Ela é destinada ao desenvolvimento. Segurança,
alta disponibilidade, object storage, retenção definitiva e dimensionamento
serão tratados antes de uma implantação de produção.

