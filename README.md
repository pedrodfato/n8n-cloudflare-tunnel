# n8n + Docker + Cloudflare Tunnel

Setup para rodar n8n localmente e expor via domínio próprio usando Cloudflare Tunnel (sem expor porta diretamente).

## 📋 Requisitos

- Docker + Docker Compose
- Conta Cloudflare (com domínio gerenciado lá)
- `cloudflared` CLI instalado

## 🏗️ Arquitetura

```
Internet → Cloudflare → Tunnel (cloudflared) → localhost:5678 → Docker → n8n
```

Nenhuma porta exposta na sua máquina. Tudo passa pelo tunnel do Cloudflare.

---

## 🚀 Setup Inicial (primeira vez)

### 1. Preparar as variáveis de ambiente

Crie um arquivo `.env` na mesma pasta do `docker-compose.yml`:

```bash
# Timezone (Brasil)
GENERIC_TIMEZONE=America/Sao_Paulo
TZ=America/Sao_Paulo

# Domínio que vai acessar o n8n (ex: n8n.seudominio.com)
N8N_HOST=n8n.seudominio.com

# Token do Cloudflare Tunnel (veja seção abaixo)
CLOUDFLARE_TUNNEL_TOKEN=seu_token_aqui
```

⚠️ **Nunca commite o `.env` em git**. Adicione na raiz do projeto:
```bash
echo ".env" >> .gitignore
```

### 2. Criar o volume do Docker

```bash
docker volume create n8n_data
```

Isso armazena os workflows e configurações do n8n mesmo após reiniciar o container.

### 3. Autenticar no Cloudflare (cloudflared)

```bash
cloudflared tunnel login
```

Vai abrir o navegador para você autorizar. Salva as credenciais localmente.

### 4. Criar o tunnel no Cloudflare

```bash
cloudflared tunnel create n8n
```

Vai gerar um `Tunnel ID`. Salva esse valor.

### 5. Rotear o domínio para o tunnel

Substitua `n8n.seudominio.com` pelo seu domínio real:

```bash
cloudflared tunnel route dns n8n n8n.seudominio.com
```

Isso cria automaticamente um registro CNAME no Cloudflare apontando para o tunnel.

### 6. Gerar o token do tunnel

```bash
cloudflared tunnel token n8n
```

Copia esse token e cola no `.env` como `CLOUDFLARE_TUNNEL_TOKEN`.

### 7. Configurar o arquivo `config.yml` (opcional, mas recomendado)

Se quiser usar arquivo de config em vez de variáveis de ambiente, crie:

```yaml
# ~/.cloudflared/config.yml (ou /etc/cloudflared/config.yml)

tunnel: n8n
credentials-file: /home/seu_usuario/.cloudflared/seu_tunnel_id.json
protocol: http2

ingress:
  - hostname: n8n.seudominio.com
    service: http://localhost:5678
  - service: http_status:404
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
      # Timezone
      GENERIC_TIMEZONE: ${GENERIC_TIMEZONE:-America/Sao_Paulo}
      TZ: ${TZ:-America/Sao_Paulo}

      # Domínio públicoe URLs
      N8N_HOST: ${N8N_HOST}
      N8N_PROTOCOL: https  # Cloudflare fornece HTTPS
      N8N_EDITOR_BASE_URL: https://${N8N_HOST}/
      WEBHOOK_URL: https://${N8N_HOST}/

      # Segurança e funcionalidades
      N8N_PROXY_HOPS: 1  # Conta o Cloudflare como 1 proxy
      N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS: "true"  # Permissões estritas
      N8N_RUNNERS_ENABLED: "true"  # Ativa n8n Runners

    volumes:
      - n8n_data:/home/node/.n8n  # Persiste workflows e dados

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped

    command: tunnel --no-autoupdate run

    environment:
      TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}  # Token gerado no passo 6

volumes:
  n8n_data:
```

**Por que `127.0.0.1:5678`?**
- Só aceita conexões locais
- Nenhum acesso externo direto (tudo passa pelo tunnel)

---

## ▶️ Rodando o setup

### Opção 1: Apenas para desenvolvimento

```bash
docker-compose up -d
```

Verifica os logs:
```bash
docker-compose logs -f n8n
docker-compose logs -f cloudflared
```

### Opção 2: Como serviço persistente (produção)

Instala o `cloudflared` como daemon no SO:

```bash
sudo cloudflared --config /etc/cloudflared/config.yml service install
sudo systemctl enable --now cloudflared
sudo systemctl status cloudflared
```

E o Docker Compose roda normalmente:
```bash
docker-compose up -d
```

---

## 🔗 Testando

1. **Localmente:**
   ```bash
   curl http://localhost:5678
   ```

2. **Via domínio público:**
   - Abra `https://n8n.seudominio.com` no navegador
   - Deve carregar o n8n normally

3. **Verificar o tunnel:**
   ```bash
   cloudflared tunnel list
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

## 📝 Variáveis de Ambiente Explicadas

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `N8N_HOST` | Domínio público do n8n | `n8n.seudominio.com` |
| `N8N_PROTOCOL` | Protocolo (HTTPS via Cloudflare) | `https` |
| `N8N_PROXY_HOPS` | Contagem de proxies entre n8n e cliente | `1` (Cloudflare) |
| `CLOUDFLARE_TUNNEL_TOKEN` | Token de autenticação do tunnel | `[gerado no passo 6]` |
| `TZ` | Timezone (logs e workflows) | `America/Sao_Paulo` |

---

## 🔐 Segurança

- ✅ Nenhuma porta exposta na internet (apenas tunnel)
- ✅ HTTPS automático (Cloudflare)
- ✅ Token do tunnel em variável de ambiente (não no git)
- ✅ Dados persistem no volume Docker
- ✅ Permissões de arquivo reforçadas (`N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS`)

**Mantém o `.env` seguro:**
```bash
# Backup seguro (local, não na nuvem)
cp .env .env.backup
chmod 600 .env .env.backup
```

---

## 📦 Parar e Limpar

```bash
# Parar containers
docker-compose down

# Remover volume (CUIDADO: deleta workflows!)
docker volume rm n8n_data

# Remover tunnel
cloudflared tunnel delete n8n
```

---

## 📚 Referências

- [n8n Docs](https://docs.n8n.io)
- [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Docker Compose Docs](https://docs.docker.com/compose/)
