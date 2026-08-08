# n8n + Docker + Cloudflare Tunnel

Setup para rodar n8n localmente e expor via domínio próprio usando Cloudflare Tunnel (sem expor porta diretamente).

## 📋 Requisitos

- Docker + Docker Compose
- Conta Cloudflare (com domínio gerenciado lá)
- `cloudflared` CLI instalado

## 🏗️ Arquitetura

```
Internet → Cloudflare → Tunnel → localhost:5678 → Docker → n8n
```

---

## 🚀 Setup Inicial

### 1. Criar o volume do Docker

```bash
docker volume create n8n_data
```

### 2. Autenticar no Cloudflare

```bash
cloudflared tunnel login
```

### 3. Criar o tunnel

```bash
cloudflared tunnel create n8n
```

### 4. Rotear o domínio

```bash
cloudflared tunnel route dns n8n n8n.seudominio.com
```

### 5. Gerar e guardar o token

```bash
cloudflared tunnel token n8n
```

Copia o token e salva no `.env`:

```bash
CLOUDFLARE_TUNNEL_TOKEN=seu_token_aqui
N8N_HOST=n8n.seudominio.com
GENERIC_TIMEZONE=America/Sao_Paulo
TZ=America/Sao_Paulo
```

### 6. Rodar o docker-compose

```bash
docker-compose up -d
```

---

## 🐳 Docker Compose

Arquivo: `docker-compose.yml`

```yaml
version: '3.8'

services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    restart: unless-stopped

    ports:
      - "127.0.0.1:5678:5678"  # Acesso local apenas

    environment:
      GENERIC_TIMEZONE: ${GENERIC_TIMEZONE:-America/Sao_Paulo}
      TZ: ${TZ:-America/Sao_Paulo}
      N8N_HOST: ${N8N_HOST}
      N8N_PROTOCOL: https
      N8N_EDITOR_BASE_URL: https://${N8N_HOST}/
      WEBHOOK_URL: https://${N8N_HOST}/
      N8N_PROXY_HOPS: 1
      N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS: "true"
      N8N_RUNNERS_ENABLED: "true"

    volumes:
      - n8n_data:/home/node/.n8n

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped

    command: tunnel --no-autoupdate run

    environment:
      TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}

volumes:
  n8n_data:
```

---

## 🔗 Testar

```bash
# Ver os logs
docker-compose logs -f n8n
docker-compose logs -f cloudflared

# Verificar tunnel
cloudflared tunnel list

# Acessar
https://n8n.seudominio.com
```

---

## 🛠️ Troubleshooting

| Problema | Solução |
|----------|---------|
| Tunnel não conecta | Verifique `CLOUDFLARE_TUNNEL_TOKEN` no `.env` |
| n8n não inicia | Cheque `docker-compose logs n8n` para erros |
| Domínio não resolve | Aguarde alguns minutos para o DNS atualizar, ou confirme o CNAME no Cloudflare |
| HTTPS com erro | Cloudflare pode levar alguns minutos para gerar certificados |
| Webhook não funciona | Confirme que `N8N_HOST` está correto e alcançável |

---

## 📦 Parar

```bash
docker-compose down
```
