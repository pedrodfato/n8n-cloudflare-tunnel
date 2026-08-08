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

## 🚀 Setup

```bash
# 1. Criar volume
docker volume create n8n_data

# 2. Autenticar no Cloudflare
cloudflared tunnel login

# 3. Criar tunnel
cloudflared tunnel create n8n

# 4. Rotear domínio
cloudflared tunnel route dns n8n n8n.seudominio.com

# 5. Gerar token
cloudflared tunnel token n8n

# 6. Editar docker-compose.yml e substituir:
#    - ${CLOUDFLARE_TUNNEL_TOKEN} → token gerado acima
#    - ${N8N_HOST} → seu_dominio.com

# 7. Rodar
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
      - "127.0.0.1:5678:5678"

    environment:
      GENERIC_TIMEZONE: America/Sao_Paulo
      TZ: America/Sao_Paulo
      N8N_HOST: n8n.seudominio.com  # SUBSTITUIR
      N8N_PROTOCOL: https
      N8N_EDITOR_BASE_URL: https://n8n.seudominio.com/  # SUBSTITUIR
      WEBHOOK_URL: https://n8n.seudominio.com/  # SUBSTITUIR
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
      TUNNEL_TOKEN: seu_token_aqui  # SUBSTITUIR pelo token do passo 5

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
| Tunnel não conecta | Verifique se `TUNNEL_TOKEN` no docker-compose está correto |
| n8n não inicia | `docker-compose logs n8n` para erros |
| Domínio não resolve | Aguarde alguns minutos, confirme CNAME no Cloudflare |
| HTTPS erro | Cloudflare pode levar alguns minutos para gerar certificados |

---

## 📦 Parar

```bash
docker-compose down
```
