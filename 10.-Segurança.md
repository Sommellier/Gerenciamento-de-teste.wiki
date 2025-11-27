## Índice

1. [Visão Geral](#visão-geral)
2. [Autenticação e Autorização](#autenticação-e-autorização)
3. [Proteção CSRF](#proteção-csrf)
4. [Rate Limiting](#rate-limiting)
5. [Validação e Sanitização](#validação-e-sanitização)
6. [Upload de Arquivos](#upload-de-arquivos)
7. [CORS (Cross-Origin Resource Sharing)](#cors-cross-origin-resource-sharing)
8. [Headers de Segurança](#headers-de-segurança)
9. [Criptografia](#criptografia)
10. [Proteção contra Vulnerabilidades](#proteção-contra-vulnerabilidades)
11. [Boas Práticas Implementadas](#boas-práticas-implementadas)

---

## Visão Geral

Esta plataforma implementa múltiplas camadas de segurança para proteger dados sensíveis, prevenir ataques comuns e garantir a integridade do sistema. As medidas de segurança seguem as melhores práticas da indústria e estão alinhadas com os padrões OWASP Top 10.

### Arquitetura de Segurança

- **Backend**: Node.js/Express com TypeScript
- **Frontend**: Vue.js/Quasar com sanitização client-side
- **Banco de Dados**: PostgreSQL com Prisma ORM (proteção contra SQL Injection)
- **Autenticação**: JWT (JSON Web Tokens) com refresh tokens
- **Monitoramento**: New Relic para rastreamento de erros e performance

---

## Autenticação e Autorização

### 1. Autenticação JWT

#### Implementação

O sistema utiliza **JSON Web Tokens (JWT)** para autenticação stateless:

- **Access Token**: Expira em 1 hora
- **Refresh Token**: Expira em 7 dias
- **Algoritmo**: HS256 (HMAC SHA-256)
- **Secret**: Armazenado em variável de ambiente (`JWT_SECRET`)

#### Fluxo de Autenticação

```typescript
// Login gera dois tokens
{
  accessToken: "eyJhbGc...",  // 1 hora
  refreshToken: "eyJhbGc...", // 7 dias
  user: { id, name, email }
}
```

#### Middleware de Autenticação

**Localização**: `backend/src/infrastructure/auth.ts`

```typescript
// Verifica token Bearer no header Authorization
Authorization: Bearer <access_token>

// Validações realizadas:
- Token presente e formato correto
- Token válido e não expirado
- Tipo de token correto (access vs refresh)
- Payload contém userId válido
```

#### Proteções Implementadas

**Validação de tipo de token**: Impede uso de refresh token como access token  
**Expiração automática**: Tokens expirados são rejeitados  
**Verificação de integridade**: Assinatura JWT validada a cada requisição  
**Isolamento de payload**: Apenas `userId` e `email` no token (sem dados sensíveis)

### 2. Autorização Baseada em Roles

#### Sistema de Permissões

**Localização**: `backend/src/infrastructure/permissions.ts`

O sistema implementa um modelo **RBAC (Role-Based Access Control)** com as seguintes roles:

| Role | Permissões |
|------|------------|
| **OWNER** | Todas as permissões (`*`) |
| **ADMIN** | Gerenciamento completo (exceto deletar projeto) |
| **MANAGER** | Criar/editar/deletar pacotes e cenários, executar, criar bugs |
| **TESTER** | Executar cenários, criar bugs, comentar, upload evidências |
| **APPROVER** | Visualizar, comentar, aprovar/reprovar cenários |

#### Middlewares de Autorização

```typescript
// Verificar permissão específica
requirePermission('create_package')

// Verificar múltiplas permissões (qualquer uma)
requireAnyPermission('view_project', 'edit_project')

// Verificar acesso ao projeto
requireProjectAccess()

// Verificar acesso através de relacionamentos
requireProjectAccessFromScenario()
requireProjectAccessFromPackage()
requireProjectAccessFromBug()
```

#### Verificações de Segurança

**Verificação de propriedade**: Owners têm acesso total aos seus projetos  
**Verificação de membro**: Usuários devem ser membros do projeto  
**Isolamento de dados**: Usuários só acessam projetos onde são membros  
**Validação de IDs**: IDs são validados antes de consultas ao banco

---

## Proteção CSRF

### Implementação

**Localização**: `backend/src/infrastructure/csrf.ts`

O sistema implementa proteção CSRF híbrida:

1. **Rotas críticas**: Sempre requerem token CSRF
2. **Rotas com JWT**: JWT Bearer token é considerado proteção suficiente
3. **Rotas públicas**: Não requerem CSRF (login, registro, etc.)

### Rotas Críticas Protegidas

As seguintes operações **sempre** requerem token CSRF, mesmo com JWT:

- Exclusões: `/api/users/:id`, `/api/projects/:id`, `/api/scenarios/:id`, etc.
- Mudanças de senha: `/api/reset-password`, `/api/users/:id/password`
- Remoção de membros: `/api/projects/:id/members/:id/remove`

### Fluxo de Proteção

```typescript
// Frontend envia token CSRF em headers
headers: {
  'Authorization': 'Bearer <jwt_token>',
  'x-csrf-token': '<csrf_token>'
}

// Backend valida:
1. Se é rota crítica → requer CSRF token
2. Se tem Bearer token → permite (JWT protege contra CSRF)
3. Se é método de modificação sem token → rejeita
```

### Obtenção do Token CSRF

O frontend obtém o token CSRF através de uma requisição GET antes de operações críticas:

```typescript
// Frontend: src/services/api.ts
const csrfToken = await api.get('/csrf-token')
sessionStorage.setItem('csrfToken', csrfToken.data.token)
```

---

## Rate Limiting

### Implementação

**Localização**: `backend/src/infrastructure/rateLimiter.ts`

O sistema implementa rate limiting diferenciado por tipo de operação e ambiente:

### Limites por Operação

| Operação | Desenvolvimento | Produção | Janela |
|----------|----------------|----------|--------|
| **Login** | 100 req | 12 req | 15 min |
| **Registro** | 200 req | 50 req | 15 min |
| **Upload** | 100 req | 100 req | 1 hora |
| **Convites** | 50 req | 30 req | 1 hora |
| **Reset Senha** | 50 req | 5 req | 1 hora |
| **Usuário Autenticado** | 500 req | 60 req | 1 min |
| **Público** | 1000 req | 200 req | 15 min |

### Características

**Rate limiting por usuário**: Usuários autenticados têm limite individual  
**Rate limiting por IP**: Para operações públicas (login, registro)  
**Rate limiting por email**: Para reset de senha (prevenção de spam)  
**Skip successful requests**: Login não conta tentativas bem-sucedidas  
**Headers informativos**: Retorna `X-RateLimit-*` headers

### Exemplo de Resposta

```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 12
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1640995200
Retry-After: 900

{
  "message": "Muitas tentativas de login falhadas. Tente novamente em 15 minutos."
}
```

---

## Validação e Sanitização

### 1. Validação de Entrada

**Localização**: `backend/src/utils/validation.ts`

#### Validações Implementadas

**Email**: Regex RFC 5322, normalização (lowercase, trim)  
**Senha**: Mínimo 8 caracteres, validação de complexidade opcional  
**Nome**: Apenas letras, espaços, hífens (2-100 caracteres)  
**IDs**: Validação de números inteiros positivos  
**Pagination**: Validação de página e tamanho de página  
**Strings**: Sanitização contra XSS

#### Validação de Complexidade de Senha

```typescript
// Verifica (mas não bloqueia em modo não-estrito):
- Mínimo 8 caracteres
- Pelo menos 1 letra maiúscula
- Pelo menos 1 letra minúscula
- Pelo menos 1 número
- Pelo menos 1 caractere especial

// Modo estrito pode ser ativado para bloquear senhas fracas
```

### 2. Sanitização XSS

#### Backend

**Localização**: `backend/src/utils/validation.ts`

```typescript
// Sanitização com DOMPurify
sanitizeString(value: string): string
// Permite apenas: <b>, <i>, <em>, <strong>, <p>, <br>, <ul>, <ol>, <li>
// Remove: scripts, iframes, eventos inline, javascript: URLs
```

#### Frontend

**Localização**: `frontend/quasar-project/src/utils/sanitize.ts`

```typescript
// Sanitização HTML permitindo formatação básica
sanitizeHTML(html: string): Promise<string>

// Sanitização removendo TODO HTML (texto puro)
sanitizeTextOnly(html: string): Promise<string>
```

### 3. Proteção contra SQL Injection

**Prisma ORM**: Todas as queries usam Prisma (prepared statements)  
**Validação de IDs**: IDs são validados antes de queries  
**Type safety**: TypeScript previne muitos erros de tipo  
**Parâmetros tipados**: Prisma valida tipos em tempo de compilação

**Exemplo**:
```typescript
// Seguro - Prisma usa prepared statements
await prisma.user.findUnique({ where: { id: userId } })

// ❌ Nunca usado - SQL direto não é utilizado
// await db.query(`SELECT * FROM users WHERE id = ${userId}`)
```

### 4. Proteção contra NoSQL Injection

**PostgreSQL**: Banco relacional (não NoSQL)  
**Prisma**: ORM tipado previne injeção  
**Validação de tipos**: TypeScript + Prisma validam tipos

---

## Upload de Arquivos

### Implementação

**Localização**: `backend/src/utils/fileValidation.ts`

### Validações Implementadas

#### 1. Validação de Tipo MIME

Tipos permitidos por contexto:

**Evidências** (cenários de teste):
- `image/jpeg`, `image/jpg`, `image/png`
- `application/pdf`
- Limite: 5MB

**Anexos de Bugs**:
- `application/pdf`
- `application/msword` (.doc)
- `application/vnd.openxmlformats-officedocument.wordprocessingml.document` (.docx)
- `application/vnd.ms-powerpoint` (.ppt)
- `application/vnd.openxmlformats-officedocument.presentationml.presentation` (.pptx)
- `application/vnd.ms-excel` (.xls)
- `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` (.xlsx)
- Limite: 10MB

**Avatares**:
- `image/jpeg`, `image/jpg`, `image/png`, `image/gif`, `image/webp`
- Limite: 5MB

#### 2. Validação por Magic Bytes

**Verificação de conteúdo real**: Arquivos são validados pelos primeiros bytes (magic bytes)  
**Prevenção de spoofing**: Arquivo `.exe` renomeado para `.pdf` é detectado  
✅ **Biblioteca file-type**: Fallback para detecção mais robusta quando disponível

**Magic Bytes Verificados**:
```typescript
JPEG: [0xFF, 0xD8, 0xFF]
PNG:  [0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A]
PDF:  [0x25, 0x50, 0x44, 0x46] // %PDF
GIF:  [0x47, 0x49, 0x46, 0x38] // GIF8
```

#### 3. Sanitização de Nome de Arquivo

```typescript
// Remove caracteres perigosos: / \ : * ? " < > |
// Substitui espaços por underscore
// Limita tamanho a 255 caracteres
sanitizeFileName(fileName: string): string
```

#### 4. Armazenamento Seguro

**Diretórios isolados**: Uploads em `/uploads/evidences/`, `/uploads/bug-attachments/`  
**Nomes únicos**: Timestamp + random para evitar conflitos  
**Checksum SHA-256**: Calculado para integridade (armazenado no banco)  
**Validação de tamanho**: Antes e depois do upload

### Configuração Multer

```typescript
// Limites configurados
limits: {
  fileSize: 5 * 1024 * 1024 // 5MB
}

// Filtro de tipos
fileFilter: (req, file, cb) => {
  const allowedTypes = ['image/jpeg', 'image/png', 'application/pdf']
  if (allowedTypes.includes(file.mimetype)) {
    cb(null, true)
  } else {
    cb(new Error('Tipo de arquivo não permitido'))
  }
}
```

---

## CORS (Cross-Origin Resource Sharing)

### Implementação

**Localização**: `backend/src/server.ts`

### Configuração

**Origins permitidas**: Configuráveis via `ALLOWED_ORIGINS`  
**Credentials**: Habilitado (`credentials: true`)  
**Métodos permitidos**: GET, POST, PUT, DELETE, PATCH, OPTIONS  
**Headers permitidos**: Content-Type, Authorization, X-CSRF-Token, etc.

### Comportamento por Ambiente

#### Desenvolvimento
- Permite `localhost` automaticamente
- Permite origens em `ALLOWED_ORIGINS`
- Logs de aviso para origens não permitidas

#### Produção
- **Apenas** origens em `ALLOWED_ORIGINS`
- Rejeita requisições de origens não permitidas
- Aviso se `ALLOWED_ORIGINS` não estiver configurado

### Headers CORS Enviados

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization, X-CSRF-Token
Access-Control-Max-Age: 86400
```

---

## Headers de Segurança

### Helmet.js

**Localização**: `backend/src/server.ts`

O sistema utiliza **Helmet.js** para configurar headers de segurança HTTP:

```typescript
helmet({
  crossOriginResourcePolicy: { policy: 'cross-origin' },
  crossOriginEmbedderPolicy: false
})
```

### Headers Configurados

**X-Content-Type-Options**: `nosniff` - Previne MIME type sniffing  
**X-Frame-Options**: `DENY` - Previne clickjacking  
**X-XSS-Protection**: `1; mode=block` - Proteção XSS do navegador  
**Strict-Transport-Security**: Configurável (HTTPS only)  
**Content-Security-Policy**: Configurável  
**Referrer-Policy**: Controla informações de referrer

### Trust Proxy

```typescript
app.set('trust proxy', 1)
// Permite que proxies reversos (Render, Nginx) funcionem corretamente
// Importante para rate limiting por IP
```

---

## Criptografia

### 1. Hash de Senhas

**Localização**: `backend/src/utils/hash.util.ts`

**Algoritmo**: bcrypt  
**Salt Rounds**: 10 (balance entre segurança e performance)  
**Nunca armazenado em texto plano**: Todas as senhas são hasheadas

```typescript
// Hash de senha
const hashedPassword = await bcrypt.hash(password, 10)

// Verificação de senha
const isValid = await bcrypt.compare(password, hashedPassword)
```

### 2. Tokens de Reset de Senha

**Tokens aleatórios**: Gerados com `crypto.randomBytes(32)`  
**Expiração**: Tokens expiram após período configurado  
**Uso único**: Tokens são deletados após uso  
**Hash na URL**: Tokens enviados via hash (`#token=...`) para não aparecer em logs

### 3. Checksum de Arquivos

**SHA-256**: Calculado para todos os arquivos uploadados  
**Armazenado no banco**: Para verificação de integridade  
**Prevenção de duplicação**: Pode ser usado para detectar arquivos duplicados

---

## Proteção contra Vulnerabilidades

### OWASP Top 10 - Cobertura

| # | Vulnerabilidade | Proteção Implementada |
|---|----------------|----------------------|
| **A01:2021** | Broken Access Control |  RBAC, verificação de permissões, isolamento de dados |
| **A02:2021** | Cryptographic Failures |  bcrypt, HTTPS, JWT seguro |
| **A03:2021** | Injection |  Prisma ORM, validação de inputs, sanitização |
| **A04:2021** | Insecure Design |  Arquitetura em camadas, validação em múltiplos níveis |
| **A05:2021** | Security Misconfiguration |  Helmet, CORS configurado, variáveis de ambiente |
| **A06:2021** | Vulnerable Components | Dependências atualizadas, auditoria regular |
| **A07:2021** | Authentication Failures |  JWT, rate limiting, validação de senha |
| **A08:2021** | Software and Data Integrity |  Validação de arquivos, checksums, validação de tokens |
| **A09:2021** | Logging Failures |  Logger estruturado, New Relic |
| **A10:2021** | SSRF |  Validação de URLs, não permite requisições externas arbitrárias |

### Proteções Específicas

#### 1. XSS (Cross-Site Scripting)

**Sanitização backend**: DOMPurify remove scripts e HTML malicioso  
**Sanitização frontend**: DOMPurify no cliente antes de renderizar  
**Content Security Policy**: Headers CSP configuráveis  
**Escape de dados**: Dados são escapados antes de exibição

#### 2. CSRF (Cross-Site Request Forgery)

**Tokens CSRF**: Requeridos para operações críticas  
**JWT Bearer tokens**: Protegem contra CSRF em APIs REST  
**SameSite cookies**: Configurável (se usar cookies)

#### 3. Brute Force

**Rate limiting**: Limites rigorosos em login (12 req/15min em produção)  
**Account lockout**: Pode ser implementado (não está ativo)  
**Skip successful requests**: Login não conta tentativas bem-sucedidas

#### 4. Path Traversal

**Sanitização de nomes de arquivo**: Remove `../`, `..\`, etc.  
**Validação de caminhos**: Uploads em diretórios isolados  
**Validação de extensões**: Apenas extensões permitidas

#### 5. File Upload Attacks

**Validação de tipo MIME**: Verifica tipo declarado  
**Magic bytes**: Verifica conteúdo real do arquivo  
**Limite de tamanho**: Previne DoS por arquivos grandes  
**Sanitização de nomes**: Remove caracteres perigosos  
**Isolamento**: Arquivos em diretórios separados

#### 6. Information Disclosure

**Erros genéricos**: Em produção, erros não expõem stack traces  
**Logs sanitizados**: Headers sensíveis não são logados  
**Senhas nunca retornadas**: Senhas são removidas de todas as respostas  
**Tokens não expostos**: Refresh tokens não aparecem em URLs

---

## Boas Práticas Implementadas

### 1. Princípio do Menor Privilégio

**Roles granulares**: Permissões específicas por role  
**Acesso mínimo necessário**: Usuários só acessam o que precisam  
**Isolamento de dados**: Dados isolados por projeto

### 2. Defesa em Profundidade

**Múltiplas camadas**: Validação no frontend, backend e banco  
**Sanitização dupla**: Backend e frontend sanitizam dados  
**Validação em múltiplos pontos**: Input validation, business logic, database constraints

### 3. Fail Secure

**Deny by default**: Acesso negado por padrão  
**Validação estrita**: Dados inválidos são rejeitados  
**Erros não expõem informações**: Mensagens genéricas em produção

### 4. Segurança por Design

**Type safety**: TypeScript previne muitos erros  
**Validação precoce**: Validação no início dos use cases  
**Separação de concerns**: Lógica de segurança isolada

### 5. Auditoria e Logging

**Logs estruturados**: Logger centralizado  
**New Relic**: Monitoramento de erros e performance  
**Rastreamento de ações**: Histórico de execuções e mudanças

### 6. Gestão de Segredos

**Variáveis de ambiente**: Secrets em `.env` (nunca commitados)  
**JWT secret**: Armazenado em variável de ambiente  
**Database credentials**: Não hardcoded

---

## Referências

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [JWT Best Practices](https://tools.ietf.org/html/rfc8725)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)
- [Express Security Best Practices](https://expressjs.com/en/advanced/best-practice-security.html)

---

