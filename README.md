# docker-compose-lab

Exemplos prontos de infraestrutura local com Docker Compose. Cada pasta é um stack independente, focado em um caso de uso diferente.

## Stacks Disponíveis

### `spring-postgres/`
Aplicação Spring Boot + PostgreSQL.
- PostgreSQL com healthcheck antes de subir a aplicação
- Volume persistente para o banco
- Suporte a variáveis de ambiente via `.env`

```bash
cd spring-postgres
docker compose up -d
```

---

### `monitoring/`
Stack de monitoramento com Prometheus + Grafana + Node Exporter.
- Prometheus coleta métricas da aplicação e do servidor
- Grafana exposto na porta `3000` (usuário: `admin`)
- Node Exporter para métricas de sistema operacional
- Configurado para coletar métricas do Spring Boot Actuator

```bash
cd monitoring
docker compose up -d
# Grafana: http://localhost:3000
# Prometheus: http://localhost:9090
```

---

### `nginx-proxy/`
Nginx como reverse proxy com SSL termination na frente de uma aplicação Java.
- Redirect HTTP → HTTPS automático
- Configuração de upstream com balanceamento básico
- Headers de proxy configurados corretamente

```bash
cd nginx-proxy
# Gere os certificados em ./certs antes de subir
docker compose up -d
```

---

## Pré-requisitos

- Docker 24+
- Docker Compose v2+

## Variáveis de Ambiente

Cada stack suporta um arquivo `.env` na sua pasta. Exemplo para `spring-postgres`:

```env
DB_USER=postgres
DB_PASSWORD=minha_senha_segura
```
