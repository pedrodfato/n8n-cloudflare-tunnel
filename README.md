# n8n + Docker + Cloudflare Tunnel

Guia para rodar o n8n em um computador pessoal,
expondo-o através de um domínio usando Cloudflare Tunnel. 

## Arquitetura

Internet
   ↓
Cloudflare
   ↓
Cloudflare Tunnel
   ↓
localhost:<PORTA>
   ↓
Docker
   ↓
n8n

## Requisitos

- Docker
- Docker Compose
- Conta Cloudflare
- Domínio gerenciado pelo Cloudflare
- cloudflared

## 1. Criar o volume do n8n

docker volume create n8n_data

## 2. Criar o container

...

## 3. Instalar o cloudflared

...

## 4. Autenticar no Cloudflare

cloudflared tunnel login

## 5. Criar o Tunnel

cloudflared tunnel create n8n

## 6. Configurar o hostname

cloudflared tunnel route dns n8n n8n.example.com

## 7. Configurar o config.yml

...

## 8. Testar

cloudflared tunnel run n8n

## 9. Instalar como serviço

sudo cloudflared --config /etc/cloudflared/config.yml service install

sudo systemctl enable --now cloudflared
