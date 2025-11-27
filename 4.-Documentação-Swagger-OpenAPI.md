
Este projeto utiliza **Swagger/OpenAPI** para documentar todas as APIs disponíveis no backend. A documentação interativa permite visualizar, testar e entender todos os endpoints da aplicação.

## Acessando a Documentação

Após iniciar o servidor backend, a documentação Swagger estará disponível em:

```
http://localhost:3000/api-docs
```

> **Nota:** Para demonstração em localhost, certifique-se de que o servidor backend está rodando na porta 3000 (ou ajuste conforme sua configuração).

## Autenticação

### Proteção do Swagger UI

O acesso à documentação Swagger é protegido por **Basic Authentication** para evitar exposição indevida:

**Credenciais padrão (desenvolvimento):**
- **Usuário:** `admin`
- **Senha:** `admin123`

### Autenticação da API

Para testar os endpoints da API, você precisará de um token JWT. Siga estes passos:

1. **Obter token CSRF:**
   - Endpoint: `GET /api/csrf-token`
   - Não requer autenticação

2. **Fazer login:**
   - Endpoint: `POST /api/login`
   - Use as credenciais de teste:
     - **Email:** `qa.teste@exemplo.com`
     - **Senha:** `Senha123!`
   - Você receberá um `accessToken` e um `refreshToken`

3. **Autenticar no Swagger:**
   - Clique no botão **"Authorize"** (cadeado no topo da página)
   - Cole o `accessToken` no campo `bearerAuth`
   - Clique em **"Authorize"** e depois **"Close"**

4. **Para renovar o token:**
   - Use o endpoint `POST /api/refresh-token` com o `refreshToken`

> **Aviso:** As credenciais acima são apenas para demonstração. 

## Como Usar

### Visualizar Endpoints

A documentação está organizada por **tags** (categorias):

- **Autenticação** - Login, registro, tokens CSRF e refresh
- **Usuários** - Gerenciamento de usuários
- **Projetos** - CRUD de projetos
- **Cenários** - Gerenciamento de cenários de teste
- **Pacotes** - Gerenciamento de pacotes de teste
- **Execuções** - Execução de testes, bugs, comentários
- **Membros** - Gerenciamento de membros do projeto
- **Convites** - Sistema de convites para projetos
- **Upload** - Upload de arquivos (avatar, evidências)
- **Perfil** - Perfil do usuário autenticado

### Testar Endpoints

1. Expanda a seção do endpoint desejado
2. Clique em **"Try it out"**
3. Preencha os parâmetros necessários
4. Clique em **"Execute"**
5. Veja a resposta da API

### Exemplos de Requisições

Todos os endpoints incluem exemplos de requisições e respostas. Os exemplos usam dados fictícios e genéricos para demonstração.

## Endpoints Principais

### Autenticação
- `POST /api/register` - Registrar novo usuário
- `POST /api/login` - Fazer login
- `POST /api/refresh-token` - Renovar token de acesso
- `GET /api/csrf-token` - Obter token CSRF

### Projetos
- `GET /api/projects` - Listar projetos
- `POST /api/projects` - Criar projeto
- `GET /api/projects/{id}` - Obter projeto por ID
- `PUT /api/projects/{id}` - Atualizar projeto
- `DELETE /api/projects/{id}` - Deletar projeto

### Cenários
- `GET /api/packages/{packageId}/scenarios` - Listar cenários
- `POST /api/packages/{packageId}/scenarios` - Criar cenário
- `GET /api/scenarios/{id}` - Obter cenário
- `PUT /api/scenarios/{id}` - Atualizar cenário
- `DELETE /api/scenarios/{id}` - Deletar cenário
- `POST /api/scenarios/{id}/executions` - Executar cenário

### Pacotes
- `GET /api/projects/{projectId}/packages` - Listar pacotes
- `POST /api/projects/{projectId}/packages` - Criar pacote
- `POST /api/projects/{projectId}/packages/{packageId}/approve` - Aprovar pacote
- `POST /api/projects/{projectId}/packages/{packageId}/reject` - Reprovar pacote

### Execuções
- `POST /api/steps/{stepId}/comments` - Adicionar comentário
- `POST /api/steps/{stepId}/attachments` - Upload de evidência
- `PUT /api/execution/steps/{stepId}/status` - Atualizar status
- `POST /api/scenarios/{scenarioId}/bugs` - Criar bug
- `GET /api/scenarios/{scenarioId}/history` - Histórico de execução

## Configuração

### Variáveis de Ambiente

Para configurar as credenciais do Swagger, adicione ao arquivo `.env`:

```bash
# Credenciais do Swagger UI (opcional em desenvolvimento)
SWAGGER_USER=admin
SWAGGER_PASSWORD=admin123

# URL da API (usado na documentação)
API_URL=http://localhost:3000
```

### Comportamento

- **Desenvolvimento:** Se `SWAGGER_USER` e `SWAGGER_PASSWORD` não estiverem configurados, o acesso será permitido sem autenticação
- **Produção:** Sempre exige autenticação Basic Auth (usa valores padrão se não configurado)

## Exportar Especificação

A especificação OpenAPI completa pode ser exportada em formato JSON:

```
http://localhost:3000/api-docs.json
```

Isso é útil para:
- Importar no Postman
- Gerar clientes SDK automaticamente
- Integrar com outras ferramentas de documentação
- Versionamento da API

## Segurança

### Medidas Implementadas

**Basic Auth** para proteger o acesso ao Swagger UI  
**JWT Bearer Token** para autenticação nos endpoints da API  
**CSRF Protection** para operações sensíveis  
**Rate Limiting** para prevenir abuso  
**Exemplos genéricos** (sem dados reais ou tokens válidos)  
**Endpoints destrutivos** sempre exigem autenticação  

### Boas Práticas

- Nunca exponha tokens reais nos exemplos
- Use apenas dados fictícios para demonstração
- Configure credenciais fortes para produção
- Mantenha o Swagger em rota não indexada (`/api-docs`)

## Adicionando Documentação a Novas Rotas

Para documentar uma nova rota, adicione comentários JSDoc seguindo este padrão:

```typescript
/**
 * @swagger
 * /api/endpoint:
 *   get:
 *     summary: Descrição breve
 *     description: Descrição detalhada
 *     tags: [Nome da Tag]
 *     security:
 *       - bearerAuth: []
 *     parameters:
 *       - in: path
 *         name: id
 *         required: true
 *         schema:
 *           type: string
 *     responses:
 *       200:
 *         description: Sucesso
 *         content:
 *           application/json:
 *             schema:
 *               type: object
 */
```

## Para Demonstração

### Ambiente de Teste

Este Swagger está configurado para uso em **ambiente de demonstração**:

- Contém apenas dados fictícios
- Credenciais de teste documentadas
- Exemplos genéricos (sem informações sensíveis)
- Avisos sobre ambiente de demo

### Credenciais de Teste

**Swagger UI:**
- Usuário: `admin`
- Senha: `admin123`

**API (usuário de teste):**
- Email: `qa.teste@exemplo.com`
- Senha: `Senha123!`

## Recursos Adicionais

- [Documentação OpenAPI 3.0](https://swagger.io/specification/)
- [Swagger UI](https://swagger.io/tools/swagger-ui/)
- [swagger-jsdoc](https://github.com/Surnet/swagger-jsdoc)

## Troubleshooting

### Swagger não carrega

1. Verifique se o servidor está rodando
2. Confirme que a porta está correta (padrão: 3000)
3. Verifique se há erros no console do navegador

### Erro de autenticação

1. Verifique as credenciais do Basic Auth
2. Confirme que as variáveis de ambiente estão configuradas (se necessário)
3. Em desenvolvimento, tente acessar sem autenticação

### Token JWT inválido

1. Faça login novamente para obter um novo token
2. Verifique se o token não expirou (expira em 1 hora)
3. Use o endpoint de refresh token se necessário

---

**Desenvolvido para fins acadêmicos e portfólio profissional.**

