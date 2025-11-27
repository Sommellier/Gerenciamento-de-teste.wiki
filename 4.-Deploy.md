# Guia de Deploy - QA Test Manager

Este documento fornece instruções completas para fazer o deploy da aplicação QA Test Manager em produção.

## 📋 Índice

- [Requisitos](#requisitos)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Deploy do Backend](#deploy-do-backend)
- [Deploy do Frontend](#deploy-do-frontend)
- [Configuração do Banco de Dados](#configuração-do-banco-de-dados)
- [Configuração de Email](#configuração-de-email)
- [Configuração de CORS](#configuração-de-cors)
- [Configuração de Uploads](#configuração-de-uploads)
- [Rate Limiting](#rate-limiting)
- [Monitoramento e Logs](#monitoramento-e-logs)
- [Troubleshooting](#troubleshooting)

---

## Requisitos

### Backend
- **Node.js**: >= 18.18
- **PostgreSQL**: >= 12
- **npm**: >= 6.13.4

### Frontend
- **Node.js**: >= 18 (recomendado 20+)
- **npm**: >= 6.13.4

### Servidor
- **Sistema Operacional**: Linux (Ubuntu 20.04+ recomendado)
- **Memória RAM**: Mínimo 2GB (recomendado 4GB+)
- **Espaço em Disco**: Mínimo 10GB (para uploads e logs)

---

## Variáveis de Ambiente

### Backend

Crie um arquivo `.env` na raiz do diretório `backend/` com as seguintes variáveis:

```env
# Ambiente
NODE_ENV=production
PORT=3000

# Banco de Dados PostgreSQL
DATABASE_URL=postgresql://usuario:senha@host:5432/nome_do_banco

# JWT (Token de Autenticação)
JWT_SECRET=seu_jwt_secret_super_seguro_aqui_minimo_32_caracteres

# Email (Gmail)
EMAIL_FROM=seu-email@gmail.com
EMAIL_PASSWORD=sua_senha_de_app_gmail

# CORS - URLs permitidas (separadas por vírgula)
ALLOWED_ORIGINS=https://seu-frontend.com,https://www.seu-frontend.com

# Opcional: URL do Frontend (para links em emails)
FRONTEND_URL=https://seu-frontend.com
```

#### Explicação das Variáveis

| Variável | Obrigatória | Descrição |
|----------|-------------|-----------|
| `NODE_ENV` | ✅ | Deve ser `production` em produção |
| `PORT` | ⚠️ | Porta do servidor (padrão: 3000) |
| `DATABASE_URL` | ✅ | URL de conexão do PostgreSQL |
| `JWT_SECRET` | ✅ | Chave secreta para assinar tokens JWT (mínimo 32 caracteres) |
| `EMAIL_FROM` | ⚠️ | Email remetente (Gmail) |
| `EMAIL_PASSWORD` | ⚠️ | Senha de app do Gmail (não a senha normal) |
| `ALLOWED_ORIGINS` | ✅ | URLs do frontend permitidas (CORS) |
| `FRONTEND_URL` | ⚠️ | URL do frontend (para links em emails) |

> **⚠️ Importante**: Nunca commite o arquivo `.env` no repositório!

---

## Deploy do Backend

### 1. Preparação do Servidor

```bash
# Atualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar Node.js 20.x
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verificar instalação
node --version  # Deve ser >= 18.18
npm --version
```

### 2. Clonar e Configurar o Projeto

```bash
# Clonar repositório
git clone <url-do-repositorio> qa-test-manager
cd qa-test-manager/backend

# Instalar dependências
npm install

# Criar arquivo .env
nano .env
# (Cole as variáveis de ambiente listadas acima)
```

### 3. Configurar Banco de Dados

```bash
# Gerar Prisma Client
npm run prisma:generate

# Aplicar migrações
npx prisma migrate deploy

# Verificar conexão
npm run db:test
```

### 4. Build e Iniciar

```bash
# Compilar TypeScript
npm run build

# Iniciar servidor (produção)
npm start
```

### 5. Usando PM2 (Recomendado)

PM2 é um gerenciador de processos para Node.js que mantém a aplicação rodando:

```bash
# Instalar PM2 globalmente
sudo npm install -g pm2

# Iniciar aplicação com PM2
cd backend
pm2 start dist/main.js --name qa-test-manager-api

# Configurar PM2 para iniciar no boot
pm2 startup
pm2 save

# Comandos úteis do PM2
pm2 list          # Listar processos
pm2 logs           # Ver logs
pm2 restart all    # Reiniciar todos
pm2 stop all       # Parar todos
pm2 delete all     # Remover todos
```

### 6. Configurar Nginx (Reverso Proxy)

```bash
# Instalar Nginx
sudo apt install nginx

# Criar configuração
sudo nano /etc/nginx/sites-available/qa-test-manager-api
```

Conteúdo do arquivo:

```nginx
server {
    listen 80;
    server_name api.seudominio.com;

    # Redirecionar HTTP para HTTPS (opcional)
    # return 301 https://$server_name$request_uri;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        
        # Timeout para uploads grandes
        client_max_body_size 50M;
        proxy_read_timeout 300s;
        proxy_connect_timeout 300s;
    }
}
```

```bash
# Ativar site
sudo ln -s /etc/nginx/sites-available/qa-test-manager-api /etc/nginx/sites-enabled/

# Testar configuração
sudo nginx -t

# Reiniciar Nginx
sudo systemctl restart nginx
```

### 7. Configurar SSL com Let's Encrypt (Opcional mas Recomendado)

```bash
# Instalar Certbot
sudo apt install certbot python3-certbot-nginx

# Obter certificado SSL
sudo certbot --nginx -d api.seudominio.com

# Renovação automática (já configurada)
sudo certbot renew --dry-run
```

---

## Deploy do Frontend

### 1. Build do Frontend

```bash
cd frontend/quasar-project

# Instalar dependências
npm install

# Build para produção
npm run build

# O build será gerado em: frontend/quasar-project/dist/spa/
```

### 2. Deploy com Nginx

```bash
# Copiar arquivos buildados
sudo cp -r dist/spa/* /var/www/qa-test-manager/

# Criar configuração Nginx
sudo nano /etc/nginx/sites-available/qa-test-manager
```

Conteúdo do arquivo:

```nginx
server {
    listen 80;
    server_name seudominio.com www.seudominio.com;
    root /var/www/qa-test-manager;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/x-javascript application/xml+rss application/json;

    # Cache de arquivos estáticos
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # SPA - todas as rotas vão para index.html
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API - proxy para backend
    location /api {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
# Ativar site
sudo ln -s /etc/nginx/sites-available/qa-test-manager /etc/nginx/sites-enabled/

# Testar e reiniciar
sudo nginx -t
sudo systemctl restart nginx
```

### 3. Deploy Alternativo: Vercel/Netlify

O frontend também pode ser deployado em plataformas como Vercel ou Netlify:

1. Conecte seu repositório
2. Configure o diretório de build: `frontend/quasar-project`
3. Configure o comando de build: `npm run build`
4. Configure o diretório de output: `dist/spa`
5. Configure variáveis de ambiente:
   - `VITE_API_URL=https://api.seudominio.com`

---

## Configuração do Banco de Dados

### 1. Instalar PostgreSQL

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install postgresql postgresql-contrib

# Iniciar serviço
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### 2. Criar Banco de Dados

```bash
# Acessar PostgreSQL
sudo -u postgres psql

# Criar banco e usuário
CREATE DATABASE qa_test_manager;
CREATE USER qa_user WITH ENCRYPTED PASSWORD 'senha_segura_aqui';
GRANT ALL PRIVILEGES ON DATABASE qa_test_manager TO qa_user;
\q
```

### 3. Aplicar Migrações

```bash
cd backend

# Configurar DATABASE_URL no .env
# DATABASE_URL=postgresql://qa_user:senha_segura_aqui@localhost:5432/qa_test_manager

# Gerar Prisma Client
npm run prisma:generate

# Aplicar migrações
npx prisma migrate deploy
```

### 4. Backup Automático (Recomendado)

```bash
# Criar script de backup
sudo nano /usr/local/bin/backup-qa-db.sh
```

```bash
#!/bin/bash
BACKUP_DIR="/var/backups/postgresql"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="qa_test_manager"
DB_USER="qa_user"

mkdir -p $BACKUP_DIR
pg_dump -U $DB_USER -d $DB_NAME > $BACKUP_DIR/qa_test_manager_$DATE.sql

# Manter apenas últimos 7 dias
find $BACKUP_DIR -name "qa_test_manager_*.sql" -mtime +7 -delete
```

```bash
# Tornar executável
sudo chmod +x /usr/local/bin/backup-qa-db.sh

# Agendar backup diário (crontab)
sudo crontab -e
# Adicionar: 0 2 * * * /usr/local/bin/backup-qa-db.sh
```

---

## Configuração de Email

### 1. Configurar Gmail para Envio de Emails

1. Acesse sua conta Google: https://myaccount.google.com/
2. Vá em **Segurança** → **Verificação em duas etapas** (ativar se não estiver)
3. Vá em **Senhas de app** → **Selecionar app** → **Email** → **Selecionar dispositivo**
4. Copie a senha gerada
5. Use essa senha na variável `EMAIL_PASSWORD` do `.env`

### 2. Testar Envio de Email

```bash
# No backend, você pode testar enviando um email de teste
# (criar um script temporário ou usar o Prisma Studio)
```

---

## Configuração de CORS

O CORS é configurado automaticamente baseado na variável `ALLOWED_ORIGINS`.

### Formato

```env
ALLOWED_ORIGINS=https://seudominio.com,https://www.seudominio.com,https://app.seudominio.com
```

### Importante

- **Em produção**: `ALLOWED_ORIGINS` é **obrigatória**
- URLs devem incluir o protocolo (`https://`)
- Múltiplas URLs separadas por vírgula
- Sem espaços entre URLs

---

## Configuração de Uploads

### 1. Criar Diretórios de Upload

```bash
cd backend

# Criar diretórios
mkdir -p uploads/evidences
mkdir -p uploads/bug-attachments
mkdir -p uploads/avatars

# Configurar permissões
chmod -R 755 uploads/
```

### 2. Configurar Permissões no Servidor

```bash
# Garantir que o usuário do Node.js tem permissão de escrita
sudo chown -R $USER:$USER uploads/
chmod -R 755 uploads/
```

### 3. Backup de Uploads (Opcional)

```bash
# Criar script de backup
sudo nano /usr/local/bin/backup-uploads.sh
```

```bash
#!/bin/bash
BACKUP_DIR="/var/backups/uploads"
SOURCE_DIR="/caminho/para/backend/uploads"
DATE=$(date +%Y%m%d)

mkdir -p $BACKUP_DIR
tar -czf $BACKUP_DIR/uploads_$DATE.tar.gz -C $SOURCE_DIR .

# Manter apenas últimos 30 dias
find $BACKUP_DIR -name "uploads_*.tar.gz" -mtime +30 -delete
```

---

## Rate Limiting

A aplicação usa rate limiting específico por operação:

| Operação | Limite Produção | Janela |
|----------|----------------|--------|
| Login | 15 tentativas | 15 minutos |
| Registro | 50 registros | 15 minutos |
| Upload | 100 uploads | 1 hora |
| Convites | 30 convites | 1 hora |
| Rotas Públicas | 200 requisições | 15 minutos |

> **Nota**: Não há limite geral para rotas autenticadas normais, permitindo uso em faculdade com múltiplos usuários no mesmo IP.

---

## Monitoramento e Logs

### 1. Logs do PM2

```bash
# Ver logs em tempo real
pm2 logs qa-test-manager-api

# Ver apenas erros
pm2 logs qa-test-manager-api --err

# Ver últimas 100 linhas
pm2 logs qa-test-manager-api --lines 100
```

### 2. Logs do Nginx

```bash
# Logs de acesso
sudo tail -f /var/log/nginx/access.log

# Logs de erro
sudo tail -f /var/log/nginx/error.log
```

### 3. Monitoramento de Recursos

```bash
# Monitorar com PM2
pm2 monit

# Verificar uso de recursos
htop
```

---

## Troubleshooting

### Erro: "Cannot find module"

```bash
# Reinstalar dependências
cd backend
rm -rf node_modules package-lock.json
npm install
npm run build
```

### Erro: "Prisma Client not generated"

```bash
cd backend
npm run prisma:generate
```

### Erro: "Database connection failed"

1. Verificar se PostgreSQL está rodando: `sudo systemctl status postgresql`
2. Verificar `DATABASE_URL` no `.env`
3. Testar conexão: `npm run db:test`

### Erro: "CORS blocked"

1. Verificar `ALLOWED_ORIGINS` no `.env`
2. Verificar se a URL do frontend está na lista
3. Reiniciar o servidor após alterar `.env`

### Erro: "Upload failed" (500)

1. Verificar se diretórios `uploads/` existem
2. Verificar permissões: `chmod -R 755 uploads/`
3. Verificar espaço em disco: `df -h`

### Erro: "JWT secret not configured"

1. Verificar se `JWT_SECRET` está no `.env`
2. Reiniciar o servidor após adicionar

### Porta já em uso

```bash
# Verificar qual processo está usando a porta
sudo lsof -i :3000

# Matar processo (substituir PID)
kill -9 <PID>
```

### Reiniciar Aplicação

```bash
# Com PM2
pm2 restart qa-test-manager-api

# Sem PM2
# Parar processo atual (Ctrl+C) e iniciar novamente
npm start
```

---

## Checklist de Deploy

- [ ] Node.js >= 18.18 instalado
- [ ] PostgreSQL instalado e rodando
- [ ] Banco de dados criado
- [ ] Arquivo `.env` configurado com todas as variáveis
- [ ] `JWT_SECRET` com pelo menos 32 caracteres
- [ ] `ALLOWED_ORIGINS` configurado corretamente
- [ ] Prisma Client gerado (`npm run prisma:generate`)
- [ ] Migrações aplicadas (`npx prisma migrate deploy`)
- [ ] Build do backend executado (`npm run build`)
- [ ] Diretórios `uploads/` criados com permissões corretas
- [ ] PM2 configurado (opcional mas recomendado)
- [ ] Nginx configurado como reverse proxy
- [ ] SSL configurado (Let's Encrypt)
- [ ] Build do frontend executado
- [ ] Frontend deployado (Nginx ou Vercel/Netlify)
- [ ] Testes de conexão realizados
- [ ] Backup do banco de dados configurado
- [ ] Monitoramento configurado

---

