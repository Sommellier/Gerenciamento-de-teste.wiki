## Índice

1. [Por que testamos (motivos)](#por-que-testamos-motivos)  
2. [Visão Geral](#visão-geral)  
3. [O que testamos (escopo funcional da plataforma)](#o-que-testamos-escopo-funcional-da-plataforma)  
4. [Tipos de teste que mantemos](#tipos-de-teste-que-mantemos)  
5. [Como medimos a qualidade](#como-medimos-a-qualidade)  
6. [CI/CD no GitHub](#cicd-no-github)  
7. [Rastreabilidade leve (o-que-foi-testado)](#rastreabilidade-leve-o-que-foi-testado)  
8. [Política de bugs e regressões](#política-de-bugs-e-regressões)  
9. [Roadmap de melhoria contínua](#roadmap-de-melhoria-contínua)  
10. [Glossário rápido](#glossário-rápido)  

11. [Documentação de Testes - Backend](#documentação-de-testes---backend)  
    - [1. Stack de Testes](#1-stack-de-testes)  
    - [2. Organização e Convenções](#2-organização-e-convenções)  
    - [3. Estratégia de Dados em Teste](#3-estratégia-de-dados-em-teste)  
    - [4. Escopo e Critérios por Camada](#4-escopo-e-critérios-por-camada)  
    - [5. Segurança](#5-segurança)  
    - [6. Configuração](#6-configuração)  
    - [7. Métricas e Cobertura](#7-métricas-e-cobertura)  
    - [8. Boas Práticas](#8-boas-práticas)  
    - [9. Exemplos Práticos](#9-exemplos-práticos)  
    - [10. Conclusão](#10-conclusão)  

12. [Documentação de Testes - Frontend](#documentação-de-testes---frontend)  
    - [1. Stack de Testes](#1-stack-de-testes-1)  
    - [2. Organização e Convenções](#2-organização-e-convenções-1)  
    - [3. Estratégia de Mocking](#3-estratégia-de-mocking)  
    - [4. Escopo e Critérios por Camada](#4-escopo-e-critérios-por-camada-1)  
    - [5. Configuração](#5-configuração-1)  
    - [6. Métricas e Cobertura](#6-métricas-e-cobertura-1)  
    - [7. Boas Práticas](#7-boas-práticas-1)  
    - [8. Exemplos Práticos](#8-exemplos-práticos-1)  
    - [9. Stubs e Mocks Comuns](#9-stubs-e-mocks-comuns)  
    - [10. Tratamento de Erros](#10-tratamento-de-erros)  
    - [11. Conclusão](#11-conclusão)  

## Por que testamos (motivos)
1. **Confiabilidade do produto:** garantir que os fluxos essenciais funcionem sempre, evitando quebras em produção.  
2. **Prevenção de regressões:** cada mudança é verificada contra comportamentos já estabilizados, mantendo a plataforma previsível.  
3. **Velocidade com segurança:** testes automatizados permitem evoluir rápido sem aumentar o risco técnico.  
4. **Qualidade percebida:** menos erros visíveis ao usuário, mais confiança da operação e dos stakeholders.  
5. **Rastreabilidade do que foi validado:** saber “o que testamos” e “o que ficou de fora” por módulo/fluxo.  
6. **Manutenibilidade do código:** testes servem como documentação viva e facilitam refatorações.  
7. **Redução de custo de falhas:** encontrar o erro cedo é muito mais barato do que corrigir após o deploy.  
8. **Base para métricas:** cobertura e análise estática mostram tendências e prioridades de melhoria contínua.  
9. **Segurança básica:** autenticação/autorização e operações sensíveis recebem verificação dedicada.  
10. **Onboarding mais rápido:** novos membros entendem o comportamento esperado lendo/rodando os testes.

---

## Visão Geral
- Este repositório adota **qualidade contínua** em modo **push direto**.  
- A cada _commit/push_, o pipeline executa testes e análise do código, publicando resultados e **bloqueando o deploy** quando a saúde está abaixo do combinado.  
- **Meta mínima de cobertura:** **≥ 80%** (global e/ou código novo, conforme configuração).  
- **Sonar** monitora bugs, code smells, duplicação e vulnerabilidades (Quality Gate).

---

## O que testamos (escopo funcional da plataforma)

- **Fluxos críticos do usuário:** autenticação/login, navegação principal, CRUDs e relatórios.  
- **Regras de negócio:** validações, cálculos, transições de status previstas na RFC.  
- **Integrações e API:** respostas, erros esperados e limites operacionais.  
- **Interface e experiência:** elementos essenciais, acessibilidade básica e usabilidade de tela.  
- **Segurança essencial:** autenticação, autorização e proteção de operações sensíveis.

> A abrangência acompanha o que está na RFC e evolui conforme novas funcionalidades entram.

---

## Tipos de teste que mantemos
- **Unitários:** funções, serviços e componentes isolados — feedback rápido.  
- **Integração:** colaboração entre módulos (ex.: API + banco) — garante contratos internos.  
- **End-to-End (E2E):** jornadas principais no navegador — prova ponta a ponta do que o usuário faz.  
- **Manuais guiados (com roteiro):** complementam gaps e validam UX/acessibilidade quando necessário.

> Pirâmide de testes: priorizamos **unitários e integração**; **E2E** cobre os fluxos mais críticos.

---

## Como medimos a qualidade

- **Cobertura de código:** acompanhada a cada push; **meta ≥ 80%**.  
- **Quality Gate do Sonar:** análise estática (bugs, smells, duplicação, segurança).  
- **Indicadores do pipeline:** sucesso/falha dos jobs (lint, testes, build, análise).  
- **Evidências:** relatórios/prints/vídeos dos testes ficam anexados como artefatos da execução.

---

## CI/CD no GitHub 
**Integração Contínua (CI)** — dispara **a cada push**:
- Lint (estilo de código) e testes. 
- Geração de relatórios de cobertura.  
- Envio da análise para o **Sonar** e leitura do **Quality Gate**.

**Entrega/Deploy Contínuo (CD)** — apenas se:
1. **Build verde** (lint + testes passando).  
2. **Cobertura ≥ 80%** (quando configurado como gate do job).  
3. **Quality Gate do Sonar aprovado** (se configurado para quebrar build).

---

## Rastreabilidade leve (o que foi testado)
- Casos de teste nomeados por **módulo/fluxo** (ex.: `auth`, `projetos`, `relatorios`).  
- Commits mencionam **fluxo afetado** e, quando útil, o cenário validado.  
- Artefatos do pipeline registram a execução (relatórios)

---

## Política de bugs e regressões
- Registrar **passos para reproduzir** e **impacto**.  
- Criar/ajustar um **teste que falha** reproduzindo o problema, aplicar a correção e garantir build verde.  
- Monitorar reincidências para priorizar melhorias estruturais.

---

## Roadmap de melhoria contínua

- Elevar cobertura acima de **80%** nos módulos.  
- Ampliar **E2E** para jornadas completas de maior risco.  
- Incluir **checagens simples de performance** em endpoints mais acessados.  
- Evoluir critérios de **acessibilidade** (teclado, contraste, leitor de tela).

---

## Glossário rápido
- **Cobertura:** % do código executado pelos testes.  
- **Quality Gate (Sonar):** regras mínimas para considerar a mudança “saudável”.  
- **CI/CD:** automação de testes/análises (CI) e de entrega/deploy (CD).  
- **E2E:** teste de ponta a ponta simulando o uso real.

---

**Resumo:** testamos para **confiar na plataforma**, **evitar regressões**, **evoluir rápido com segurança** e **manter rastreabilidade**. Em modo **push direto**, a cada mudança rodamos testes, checamos **cobertura ≥ 80%** e passamos pelo **Sonar**; só então liberamos o **deploy**.

# Documentação de Testes - Backend

## 1. Stack de Testes

### Ferramentas Utilizadas

#### Jest
- **Versão**: 29.7.0
- **Função**: Executor de testes, assertions e métricas de cobertura
- **Configuração**: `jest.config.ts`
- **Setup**: `jest.setup.js` (configura variáveis de ambiente de teste)
- **Cobertura**: Relatórios LCOV e text-summary

#### Supertest
- **Versão**: 7.1.4
- **Função**: Chamadas HTTP simuladas para validar rotas/controllers Express
- **Uso**: Testes de integração que verificam contratos HTTP completos

#### Prisma
- **Versão**: 6.8.2
- **Função**: ORM para interação com banco de dados em testes
- **Modo de Teste**: Usa `DATABASE_URL` configurada (SQLite em dev/test, PostgreSQL em produção)
- **Migrations**: Aplicadas automaticamente via Prisma Client

#### TypeScript
- **Versão**: 5.8.3
- **Função**: Tipagem estática e qualidade de código
- **Configuração**: `tsconfig.json` com strict mode habilitado

## 2. Organização e Convenções

### Estrutura de Diretórios

```
backend/src/tests/
├── aplication/          # Testes unitários de use-cases
│   ├── execution/
│   ├── invitations/
│   ├── members/
│   ├── packages/
│   ├── profile/
│   ├── projetos/
│   ├── reports/
│   ├── scenarios/
│   ├── upload/
│   └── user/
├── controllers/         # Testes unitários de controllers (isolados)
├── infrastructure/      # Testes de infraestrutura (auth, permissions, prisma)
├── integration/         # Testes de integração (rotas + banco)
│   ├── database/
│   ├── execution/
│   ├── invitations/
│   ├── members/
│   ├── packages/
│   ├── profile/
│   ├── project/
│   ├── scenarios/
│   ├── upload/
│   └── user/
├── routes/              # Testes de definição de rotas
├── schemas/             # Testes de schemas de validação
├── services/            # Testes de serviços auxiliares
└── utils/               # Testes de utilitários
```

### Convenções de Nomenclatura

- **Arquivos de teste**: `*.spec.ts` (ex: `createProject.use-case.spec.ts`)
- **Organização por módulo**: Testes agrupados por domínio (auth, projetos, packages, etc.)
- **Estrutura de testes**: `describe` para agrupar, `it` para casos individuais

### Padrões de Isolamento

#### Testes Unitários (Use Cases)
- **Mock do Prisma**: Usa `jest.spyOn()` para mockar métodos do Prisma
- **Isolamento**: Cada teste é independente, sem dependência de estado anterior
- **Exemplo**:
```typescript
jest.spyOn(prisma.project, 'create').mockResolvedValueOnce(mockProject)
```

#### Testes de Integração (Controllers + DB)
- **Banco Real**: Usa banco de dados real via Prisma
- **Limpeza**: `deleteMany()` no `beforeEach` para garantir estado limpo
- **Transações**: Uso de `prisma.$transaction()` para operações atômicas quando necessário
- **Exemplo**:
```typescript
beforeEach(async () => {
  await prisma.user.deleteMany()
  await prisma.project.deleteMany()
})
```

### Funções Auxiliares

#### Geração de Dados Únicos
```typescript
const unique = (p: string) => `${p}_${Date.now()}_${Math.random().toString(36).slice(2)}`
```

#### Geração de Tokens JWT
```typescript
function tokenFor(id: number) {
  const secret = process.env.JWT_SECRET || 'test-secret'
  return jwt.sign({ id }, secret, { expiresIn: '1h' })
}
```

#### Seed de Dados Básicos
Funções auxiliares para criar dados de teste (ex: `seedBasic()` em `removeMember.use-case.spec.ts`)

---

## 3. Estratégia de Dados em Teste

### Banco de Dados

- **Tipo**: Banco real (PostgreSQL em produção, SQLite em dev/test)
- **Configuração**: Via `DATABASE_URL` em `.env` ou `jest.setup.js`
- **Isolamento**: Cada suíte de testes limpa o banco antes de executar

### Semeadura Controlada

- **Princípio**: Criar apenas o mínimo necessário por cenário
- **Método**: Dados criados inline nos testes ou via funções auxiliares
- **Exemplo**:
```typescript
const user = await prisma.user.create({
  data: {
    name: 'Test User',
    email: unique('test') + '@example.com',
    password: 'secret'
  }
})
```

### Reset do Estado

#### Padrão de Limpeza
```typescript
beforeEach(async () => {
  // Ordem respeitando foreign keys
  await prisma.passwordResetToken.deleteMany()
  await prisma.execution.deleteMany()
  await prisma.userOnProject.deleteMany()
  await prisma.project.deleteMany()
  await prisma.user.deleteMany()
})
```

#### Uso de Transações
```typescript
await prisma.$transaction([
  prisma.testScenarioStep.deleteMany(),
  prisma.testScenario.deleteMany(),
  prisma.testPackage.deleteMany()
])
```

### Dados Sintéticos

- **Abordagem**: Dados criados manualmente, não gerados por Faker
- **Técnica**: Função `unique()` para garantir unicidade (emails, nomes)
- **Vantagem**: Dados previsíveis e controlados

---

## 4. Escopo e Critérios por Camada

### Testes Unitários (Use Cases)

#### Localização
`src/tests/aplication/`

#### Objetivos
- Validar regras de negócio isoladas
- Testar validações de entrada
- Verificar tratamento de erros
- Cobrir fluxos de sucesso e erro

#### Padrão de Teste
```typescript
describe('createProject.use-case', () => {
  it('cria projeto com nome/descrição aparados', async () => {
    const project = await createProject({
      ownerId: ownerA,
      name: '  Meu Projeto  ',
      description: '  desc  ',
    })
    expect(project.name).toBe('Meu Projeto')
    expect(project.description).toBe('desc')
  })

  it('não permite nome duplicado para o mesmo dono (409)', async () => {
    await createProject({ ownerId: ownerA, name: 'Repetido' })
    await expect(
      createProject({ ownerId: ownerA, name: 'Repetido' })
    ).rejects.toMatchObject({ status: 409 })
  })
})
```

#### Cobertura Típica

- Validação de parâmetros (tipos, ranges, formatos)
- Regras de negócio (duplicação, autorização)
- Casos de erro (404, 403, 409, 400)
- Casos de sucesso (criação, atualização, remoção)

### Testes de Integração (Controllers + DB)

#### Localização
`src/tests/integration/`

#### Objetivos

- Validar fluxo completo HTTP → Controller → Use Case → DB
- Verificar contratos HTTP (status codes, payloads, headers)
- Testar autenticação e autorização
- Validar limites (tamanho, paginação)

#### Padrão de Teste
```typescript
describe('createProject.controller', () => {
  it('cria projeto com autenticação válida', async () => {
    const token = tokenFor(ownerId)
    const response = await request(app)
      .post('/projects')
      .set('Authorization', `Bearer ${token}`)
      .send({ name: 'Test Project' })
    
    expect(response.status).toBe(201)
    expect(response.body).toHaveProperty('id')
    expect(response.body.name).toBe('Test Project')
  })

  it('retorna 401 quando não autenticado', async () => {
    const response = await request(app)
      .post('/projects')
      .send({ name: 'Test Project' })
    
    expect(response.status).toBe(401)
  })
})
```

#### Cobertura Típica

- Autenticação (token válido/inválido/ausente)
- Autorização (perfis, escopos)
- Validação de entrada (body, params, query)
- Status codes corretos (200, 201, 400, 401, 403, 404, 409, 500)
- Estrutura de resposta (payload, mensagens de erro)

### Testes de Rotas

#### Localização
`src/tests/routes/`

#### Objetivos
- Verificar mapeamento de rotas
- Validar middlewares aplicados
- Testar CORS e configurações de servidor

#### Padrão de Teste
```typescript
describe('project.routes', () => {
  it('POST /projects → chama createProjectController', async () => {
    const res = await request(app)
      .post('/projects')
      .send({ name: 'Proj 1' })
    
    expect(res.status).toBe(201)
    expect(createProjectController).toHaveBeenCalledTimes(1)
  })
})
```

### Testes de Infraestrutura

#### Localização
`src/tests/infrastructure/`

#### Componentes Testados
- **auth.spec.ts**: Middleware de autenticação JWT
- **permissions.spec.ts**: Controle de permissões por role
- **prisma.spec.ts**: Conexão e configuração do Prisma

#### Padrão de Teste
```typescript
describe('auth middleware', () => {
  it('deve autenticar com token válido', () => {
    const token = jwt.sign({ userId: 123 }, secret)
    mockReq.headers = { authorization: `Bearer ${token}` }
    
    auth(mockReq as Request, mockRes as Response, mockNext)
    
    expect(mockNext).toHaveBeenCalled()
    expect(mockReq.user).toEqual({ id: 123 })
  })
})
```

### Testes de Utilitários

#### Localização
`src/tests/utils/`

#### Componentes Testados
- **validation.spec.ts**: Funções de validação (email, IDs, enums, etc.)
- **appError.spec.ts**: Classe de erro customizada
- **email.util.spec.ts**: Utilitários de email
- **logger.spec.ts**: Sistema de logging

#### Padrão de Teste
```typescript
describe('validateEmail', () => {
  it('deve aceitar email válido', () => {
    const result = validateEmail('test@example.com')
    expect(result).toBe('test@example.com')
  })

  it('deve lançar erro para email inválido', () => {
    expect(() => validateEmail('invalid')).toThrow(AppError)
  })
})
```

---

## 5. Segurança

### Autenticação

#### Testes de Token
- Token válido: Verifica que `req.user` é populado corretamente
- Token inválido: Retorna 401
- Token ausente: Retorna 401
- Token expirado: Retorna 401
- Formato incorreto: Retorna 401

#### Exemplo
```typescript
it('deve rejeitar quando não há header de autorização', () => {
  mockReq.headers = {}
  auth(mockReq as Request, mockRes as Response, mockNext)
  
  expect(mockRes.status).toHaveBeenCalledWith(401)
  expect(mockRes.json).toHaveBeenCalledWith({ message: 'Não autenticado' })
})
```

### Autorização

#### Testes de Roles
- **OWNER**: Pode realizar todas as operações
- **MANAGER**: Pode gerenciar TESTER/APPROVER, não pode gerenciar OWNER/MANAGER
- **TESTER/APPROVER**: Permissões limitadas

#### Exemplo
```typescript
it('403 quando MANAGER tenta remover OWNER', async () => {
  const { project, owner1, manager1 } = await seedBasic()
  await expect(
    removeMember({ projectId: project.id, requesterId: manager1.id, targetUserId: owner1.id })
  ).rejects.toMatchObject({ statusCode: 403 })
})
```

### Testes Negativos

#### Casos Cobertos
- Credenciais inválidas
- Token expirado
- Acesso negado (403)
- Operações sensíveis protegidas
- Validação de entrada maliciosa

---

## 6. Configuração

### Jest Configuration (`jest.config.ts`)

```typescript
{
  preset: 'ts-jest',
  testEnvironment: 'node',
  collectCoverage: true,
  collectCoverageFrom: [
    "src/**/*.{ts,tsx,js,jsx}",
    "!src/**/*.d.ts",
    "!src/tests/**",
    "!src/main.ts"
  ],
  coverageDirectory: "coverage",
  coverageReporters: ["lcov", "text-summary"],
  setupFilesAfterEnv: ["<rootDir>/jest.setup.js"],
  testTimeout: 30000
}
```

### Setup de Testes (`jest.setup.js`)

```javascript
require('dotenv').config({ path: '.env' })

if (!process.env.JWT_SECRET) {
  process.env.JWT_SECRET = 'test-secret-key-for-jwt-tokens'
}
if (!process.env.NODE_ENV) {
  process.env.NODE_ENV = 'test'
}
if (!process.env.DATABASE_URL) {
  process.env.DATABASE_URL = 'file:./dev.db'
}
```

### Scripts NPM

```json
{
  "test": "cross-env NODE_ENV=test jest --runInBand",
  "test:coverage": "cross-env NODE_ENV=test jest --coverage --runInBand",
  "test:unit": "cross-env NODE_ENV=test jest --runInBand __tests__/unit",
  "test:integration": "cross-env NODE_ENV=test jest --runInBand __tests__/integration"
}
```

---

## 7. Métricas e Cobertura

### Cobertura Atual

- **Total de arquivos de teste**: 127 arquivos
- **Total de casos de teste**: ~2820 casos (estimado)
- **Cobertura típica**: 70-100% em módulos críticos

### Relatórios

- **Formato**: LCOV e text-summary
- **Localização**: `backend/coverage/`
- **Visualização**: HTML em `coverage/lcov-report/index.html`

### Critérios de Qualidade

- **Linhas**: Mínimo 80% 
- **Funções**: Mínimo 80%
- **Branches**: Mínimo 80%
- **Statements**: Mínimo 80%

---

## 8. Boas Práticas

### 1. Isolamento de Testes
- Sempre limpar o banco no `beforeEach`
- Não depender de ordem de execução
- Usar dados únicos (`unique()`)

### 2. Nomenclatura Clara
- Descrever o comportamento esperado no nome do teste
- Agrupar testes relacionados com `describe`
- Usar `it.each` para testes parametrizados

### 3. Mocks Apropriados
- Mock apenas o necessário (use cases unitários)
- Use banco real em testes de integração
- Limpar mocks no `beforeEach`

### 4. Assertions Específicas
- Verificar status codes exatos
- Validar estrutura de resposta
- Testar mensagens de erro

### 5. Dados de Teste
- Criar apenas o necessário
- Usar funções auxiliares para reutilização
- Garantir unicidade com `unique()`

---

## 9. Exemplos Práticos

### Teste Unitário Completo

```typescript
// src/tests/aplication/projetos/createProject.use-case.spec.ts
import { createProject } from '../../../application/use-cases/projetos/createProject.use-case'
import { prisma } from '../../../infrastructure/prisma'

const unique = (p: string) => `${p}_${Date.now()}_${Math.random().toString(36).slice(2)}`

let ownerId: number

beforeEach(async () => {
  await prisma.project.deleteMany()
  await prisma.user.deleteMany()
  
  const user = await prisma.user.create({
    data: {
      name: 'Owner',
      email: unique('owner') + '@example.com',
      password: 'secret'
    }
  })
  ownerId = user.id
})

describe('createProject', () => {
  it('cria projeto com sucesso', async () => {
    const project = await createProject({
      ownerId,
      name: 'My Project',
      description: 'Description'
    })
    
    expect(project.name).toBe('My Project')
    expect(project.ownerId).toBe(ownerId)
  })

  it('rejeita quando ownerId é inválido', async () => {
    await expect(
      createProject({ ownerId: 0, name: 'Test' })
    ).rejects.toMatchObject({ statusCode: 400 })
  })
})
```

### Teste de Integração Completo

```typescript
// src/tests/integration/project/createProject.controller.spec.ts
import request from 'supertest'
import express from 'express'
import { createProjectController } from '../../../controllers/project/createProject.controller'
import { prisma } from '../../../infrastructure/prisma'

function tokenFor(id: number) {
  return jwt.sign({ id }, process.env.JWT_SECRET || 'test-secret')
}

let app: express.Express
let ownerId: number

beforeAll(async () => {
  app = express()
  app.use(express.json())
  app.post('/projects', auth, createProjectController)
  
  const user = await prisma.user.create({
    data: { name: 'Owner', email: unique('owner') + '@example.com', password: 'secret' }
  })
  ownerId = user.id
})

beforeEach(async () => {
  await prisma.project.deleteMany()
})

describe('POST /projects', () => {
  it('cria projeto com autenticação válida', async () => {
    const response = await request(app)
      .post('/projects')
      .set('Authorization', `Bearer ${tokenFor(ownerId)}`)
      .send({ name: 'Test Project' })
    
    expect(response.status).toBe(201)
    expect(response.body).toHaveProperty('id')
  })

  it('retorna 401 sem autenticação', async () => {
    const response = await request(app)
      .post('/projects')
      .send({ name: 'Test Project' })
    
    expect(response.status).toBe(401)
  })
})
```

---

## 10. Conclusão

Esta documentação descreve a estratégia de testes implementada no backend da plataforma de gerenciamento de testes. A abordagem combina:

- **Testes unitários** para regras de negócio isoladas
- **Testes de integração** para fluxos HTTP completos
- **Banco de dados real** para validar constraints e queries
- **Isolamento rigoroso** para garantir reprodutibilidade
- **Cobertura abrangente** de casos de sucesso e erro

A estrutura permite manutenção, escalabilidade e confiança na qualidade do código.

<p align="center">
  <img src="https://github.com/Sommellier/Gerenciamento-de-teste/blob/main/docs/testes/Captura%20de%20tela%202025-11-02%20121738.png" alt="Figura 2 - Casos de uso do gerenciamento de projetos de teste" width="600">
</p>
<p align="center"><em>Figura 1 – Cenários de testes unitários do back-end</em></p>

# Documentação de Testes - Frontend

## 1. Stack de Testes

### Ferramentas Utilizadas

#### Vitest
- **Versão**: 2.1.8
- **Função**: Executor de testes, assertions e métricas de cobertura
- **Configuração**: `vitest.config.ts`
- **Setup**: `testes/setup.ts` (configura mocks globais)
- **Cobertura**: Relatórios HTML, LCOV e JSON via v8 provider

#### Vue Test Utils
- **Versão**: 2.4.6
- **Função**: Utilitários para testar componentes Vue
- **Uso**: Renderização de componentes, interações, verificação de props/events

#### jsdom
- **Versão**: 25.0.1
- **Função**: Ambiente DOM simulado para testes
- **Configuração**: Definido em `vitest.config.ts` como `environment: 'jsdom'`

#### TypeScript
- **Versão**: 5.9.2
- **Função**: Tipagem estática e qualidade de código
- **Configuração**: `tsconfig.json` e `tsconfig.test.json` com strict mode

#### ESLint
- **Versão**: 9.14.0
- **Função**: Análise estática de código
- **Plugins**: `eslint-plugin-vue`, `@vue/eslint-config-typescript`

---

## 2. Organização e Convenções

### Estrutura de Diretórios

```
frontend/quasar-project/testes/
├── setup.ts              # Configuração global de testes
└── unit/                 # Testes unitários
    ├── App.spec.ts       # Teste do componente raiz
    ├── components/       # Testes de componentes
    │   ├── EssentialLink.spec.ts
    │   ├── ExampleComponent.spec.ts
    │   ├── models.spec.ts
    │   └── scenarios/   # Componentes de cenários
    │       ├── AttachmentsDialog.spec.ts
    │       ├── ExecutionDialog.spec.ts
    │       └── ScenarioDialog.spec.ts
    ├── pages/            # Testes de páginas/views
    │   ├── CreatePackage.spec.ts
    │   ├── Createproject.spec.ts
    │   ├── CreateScenario.spec.ts
    │   ├── DashboardPage.spec.ts
    │   ├── EditPackage.spec.ts
    │   ├── EditPackagePage.spec.ts
    │   ├── EditProjectPage.spec.ts
    │   ├── ErrorNotFound.spec.ts
    │   ├── ForgotPasswordPage.spec.ts
    │   ├── InvitesPage.spec.ts
    │   ├── LoginPage.spec.ts
    │   ├── PackageDetailsPage.spec.ts
    │   ├── PackageScenarios.spec.ts
    │   ├── PackagesPage.spec.ts
    │   ├── ProfilePage.spec.ts
    │   ├── ProjectDetails.spec.ts
    │   ├── ProjectsPage.spec.ts
    │   ├── RegisterPage.spec.ts
    │   ├── ResetPasswordPage.spec.ts
    │   ├── ScenarioDetailsPage.spec.ts
    │   ├── ScenarioExecutionPage.spec.ts
    │   └── ScenariosPage.spec.ts
    ├── router/           # Testes de roteamento
    │   ├── index.spec.ts
    │   └── routes.spec.ts
    ├── services/          # Testes de serviços de API
    │   ├── api.spec.ts
    │   ├── ect.service.spec.ts
    │   ├── execution.service.spec.ts
    │   ├── invite.service.spec.ts
    │   ├── package.service.spec.ts
    │   ├── project-details.service.spec.ts
    │   ├── project-details.service.mock.spec.ts
    │   ├── project.service.spec.ts
    │   └── scenario.service.spec.ts
    └── utils/             # Testes de utilitários
        └── helpers.spec.ts
```

### Convenções de Nomenclatura

- **Arquivos de teste**: `*.spec.ts` (ex: `ProjectDetails.spec.ts`)
- **Organização por módulo**: Testes espelham a estrutura de `src/`
- **Estrutura de testes**: `describe` para agrupar, `it` para casos individuais

### Padrões de Isolamento

#### Testes de Componentes (Páginas/Componentes)
- **Mock de Serviços**: Usa `vi.mock()` para mockar serviços de API
- **Mock de Quasar**: Mocka `useQuasar()` e componentes Quasar
- **Mock de Router**: Mocka `useRoute()` e `useRouter()`
- **Isolamento**: Cada teste é independente, sem dependência de estado anterior

#### Testes de Serviços
- **Mock do Axios**: Usa `vi.mock()` para mockar o cliente HTTP
- **Isolamento**: Cada teste verifica chamadas e respostas isoladamente

---

## 3. Estratégia de Mocking

### Mock de Serviços de API

#### Padrão de Mock
```typescript
vi.mock('src/services/api', () => ({
  default: {
    get: vi.fn(),
    post: vi.fn(),
    put: vi.fn(),
    delete: vi.fn(),
  },
}))
```

#### Uso em Testes
```typescript
vi.mocked(api.get).mockResolvedValueOnce({ data: mockProject })
const result = await projectService.getProject(1)
expect(api.get).toHaveBeenCalledWith('/projects/1')
```

### Mock de Quasar

#### Setup Global (`testes/setup.ts`)
```typescript
const mockNotify = vi.fn()
vi.mock('quasar', () => ({
  useQuasar: () => ({
    notify: mockNotify,
  }),
}))
```

#### Uso em Componentes
```typescript
vi.mock('quasar', () => ({
  Notify: {
    create: vi.fn(),
  },
  useQuasar: () => ({
    notify: vi.fn(),
    dialog: vi.fn(),
  }),
}))
```

### Mock de Vue Router

#### Padrão de Mock
```typescript
const mockRoute = {
  params: { projectId: '1' },
  query: {},
}

const mockPush = vi.fn()

vi.mock('vue-router', async () => {
  const actual = await vi.importActual('vue-router')
  return {
    ...actual,
    useRoute: () => mockRoute,
    useRouter: () => ({
      push: mockPush,
    }),
  }
})
```

### Mock de localStorage

#### Padrão de Mock
```typescript
const localStorageMock = {
  getItem: vi.fn(() => 'token-123'),
  setItem: vi.fn(),
  removeItem: vi.fn(),
}

Object.defineProperty(window, 'localStorage', {
  value: localStorageMock,
  writable: true,
})
```

### Mock de fetch

#### Padrão de Mock
```typescript
global.fetch = vi.fn()
```

---

## 4. Escopo e Critérios por Camada

### Testes de Páginas (Views)

#### Localização
`testes/unit/pages/`

#### Objetivos
- Validar renderização de componentes
- Testar interações do usuário (cliques, inputs, formulários)
- Verificar chamadas de serviços
- Testar lifecycle hooks (`onMounted`, `onActivated`, etc.)
- Validar computed properties e reatividade
- Testar navegação e redirecionamentos

#### Padrão de Teste
```typescript
describe('ProjectDetails', () => {
  let wrapper: VueWrapper<any>

  beforeEach(() => {
    vi.mocked(projectDetailsService.getProjectDetails).mockResolvedValueOnce(mockProject)
    vi.mocked(api.get).mockResolvedValueOnce({ data: mockCurrentUser })
    
    wrapper = mount(ProjectDetails, {
      global: {
        plugins: [router],
        stubs: {
          'q-table': true,
          'q-btn': true,
        },
      },
    })
  })

  it('deve carregar detalhes do projeto ao montar', async () => {
    await wrapper.vm.$nextTick()
    expect(projectDetailsService.getProjectDetails).toHaveBeenCalledWith(1)
    expect(wrapper.vm.project).toEqual(mockProject)
  })

  it('deve remover membro com sucesso', async () => {
    vi.mocked(api.delete).mockResolvedValueOnce({ data: {} })
    
    await wrapper.vm.removeMember(mockMember)
    await wrapper.vm.$nextTick()
    
    expect(api.delete).toHaveBeenCalledWith('/projects/1/members/2')
    expect(mockNotify).toHaveBeenCalledWith({
      type: 'positive',
      message: 'Membro removido com sucesso!',
    })
  })
})
```

#### Cobertura Típica
- Renderização inicial
- Carregamento de dados (`onMounted`, `onActivated`)
- Interações do usuário (cliques, inputs, selects)
- Validação de formulários
- Tratamento de erros
- Navegação e redirecionamentos
- Computed properties
- Lifecycle hooks

### Testes de Componentes

#### Localização
`testes/unit/components/`

#### Objetivos
- Validar props e eventos
- Testar slots
- Verificar renderização condicional
- Testar interações internas

#### Padrão de Teste
```typescript
describe('ScenarioDialog', () => {
  it('deve renderizar com props corretas', () => {
    const wrapper = mount(ScenarioDialog, {
      props: {
        modelValue: true,
        scenario: mockScenario,
      },
    })
    
    expect(wrapper.props('scenario')).toEqual(mockScenario)
  })

  it('deve emitir evento ao fechar', async () => {
    const wrapper = mount(ScenarioDialog, {
      props: {
        modelValue: true,
      },
    })
    
    await wrapper.find('[data-testid="close-btn"]').trigger('click')
    
    expect(wrapper.emitted('update:modelValue')).toBeTruthy()
  })
})
```

### Testes de Serviços

#### Localização
`testes/unit/services/`

#### Objetivos
- Validar chamadas HTTP corretas
- Verificar transformação de dados
- Testar tratamento de erros
- Validar parâmetros e payloads

#### Padrão de Teste
```typescript
describe('project.service', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  it('deve criar projeto com sucesso', async () => {
    const mockProject = {
      id: 1,
      name: 'Novo Projeto',
      description: 'Descrição',
    }

    vi.mocked(api.post).mockResolvedValueOnce({ data: mockProject })

    const result = await projectService.createProject({
      name: 'Novo Projeto',
      description: 'Descrição',
    })

    expect(api.post).toHaveBeenCalledWith('/projects', {
      name: 'Novo Projeto',
      description: 'Descrição',
    })
    expect(result).toEqual(mockProject)
  })

  it('deve tratar erro de rede', async () => {
    vi.mocked(api.post).mockRejectedValueOnce(new Error('Network Error'))

    await expect(
      projectService.createProject({ name: 'Test' })
    ).rejects.toThrow('Network Error')
  })
})
```

#### Cobertura Típica
- Chamadas HTTP (GET, POST, PUT, DELETE)
- Parâmetros e payloads corretos
- Transformação de dados
- Tratamento de erros (rede, 401, 404, 500)
- Headers e autenticação

### Testes de Router

#### Localização
`testes/unit/router/`

#### Objetivos
- Verificar criação de rotas
- Testar guards de navegação
- Validar redirecionamentos
- Testar histórico de navegação

#### Padrão de Teste
```typescript
describe('Router Index', () => {
  it('deve redirecionar para login quando não autenticado', async () => {
    localStorageMock.getItem.mockReturnValue(null)
    
    const router = createRouterInstance()
    await router.push('/projects')
    
    expect(router.currentRoute.value.name).toBe('login')
  })

  it('deve permitir acesso quando autenticado', async () => {
    localStorageMock.getItem.mockReturnValue('token-123')
    
    const router = createRouterInstance()
    await router.push('/projects')
    
    expect(router.currentRoute.value.name).toBe('projects')
  })
})
```

### Testes de Utilitários

#### Localização
`testes/unit/utils/`

#### Objetivos
- Validar funções auxiliares
- Testar formatação de dados
- Verificar validações
- Testar transformações

#### Padrão de Teste
```typescript
describe('helpers.ts', () => {
  describe('getInitials', () => {
    it('deve retornar iniciais quando há duas palavras', () => {
      expect(getInitials('João Silva')).toBe('JS')
    })

    it('deve retornar ? quando name é undefined', () => {
      expect(getInitials(undefined)).toBe('?')
    })
  })

  describe('formatDate', () => {
    it('deve formatar data corretamente', () => {
      const date = new Date('2024-01-15')
      expect(formatDate(date)).toBe('15/01/2024')
    })
  })
})
```

---

## 5. Configuração

### Vitest Configuration (`vitest.config.ts`)

```typescript
export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./testes/setup.ts'],
    include: [
      'src/**/*.{test,spec}.{js,mjs,cjs,ts,mts,cts,jsx,tsx}',
      'testes/**/*.{test,spec}.{js,mjs,cjs,ts,mts,cts,jsx,tsx}'
    ],
    exclude: ['node_modules', 'dist', '.idea', '.git', '.cache'],
    coverage: {
      provider: 'v8',
      reportsDirectory: 'coverage',
      reporter: ['text', 'html', 'lcov', 'json'],
      all: true,
      include: ['src/**/*.{ts,tsx,js,vue}'],
      exclude: [
        'node_modules/',
        'testes/',
        'src/**/*.d.ts',
        'src/**/*.config.*',
        'src/**/*.spec.ts',
      ],
      lines: 70,
      functions: 70,
      branches: 60,
      statements: 70,
    },
  },
})
```

### Setup de Testes (`testes/setup.ts`)

```typescript
import { vi } from 'vitest'
import { config } from '@vue/test-utils'

// Mock do Quasar
const mockNotify = vi.fn()
vi.mock('quasar', () => ({
  useQuasar: () => ({
    notify: mockNotify,
  }),
}))

// Configuração global do Vue Test Utils
config.global.mocks = {
  $q: {
    notify: mockNotify,
  },
}
```

### Scripts NPM

```json
{
  "test": "vitest",
  "test:ui": "vitest --ui",
  "test:coverage": "vitest run --coverage",
  "test:cov": "vitest run --coverage",
  "test:watch:cov": "vitest --coverage",
  "test:run": "vitest run"
}
```

---

## 6. Métricas e Cobertura

### Cobertura Atual

- **Total de arquivos de teste**: 42 arquivos
- **Total de casos de teste**: ~1331 casos (estimado)
- **Cobertura típica**: 70-100% em módulos críticos

### Relatórios

- **Formato**: HTML, LCOV e JSON
- **Localização**: `frontend/quasar-project/coverage/`
- **Visualização**: HTML em `coverage/lcov-report/index.html`

### Critérios de Qualidade

- **Linhas**: Mínimo 80% 
- **Funções**: Mínimo 50%
- **Branches**: Mínimo 60%
- **Statements**: Mínimo 70%

---

## 7. Boas Práticas

### 1. Isolamento de Testes
- Sempre limpar mocks no `beforeEach`
- Não depender de ordem de execução
- Usar dados mockados específicos por teste

### 2. Nomenclatura Clara
- Descrever o comportamento esperado no nome do teste
- Agrupar testes relacionados com `describe`
- Usar `it.each` para testes parametrizados quando apropriado

### 3. Mocks Apropriados
- Mock apenas o necessário (serviços externos, Quasar, Router)
- Use dados realistas mas controlados
- Limpar mocks no `beforeEach`

### 4. Assertions Específicas
- Verificar chamadas de API com parâmetros corretos
- Validar estrutura de dados retornados
- Testar mensagens de erro e notificações

### 5. Renderização de Componentes
- Usar `mount()` para componentes que precisam de DOM
- Usar `shallowMount()` quando possível para melhor performance
- Stub componentes pesados (q-table, q-dialog, etc.)

### 6. Async/Await
- Sempre aguardar `wrapper.vm.$nextTick()` após mudanças de estado
- Usar `await` em chamadas assíncronas
- Aguardar promises de serviços mockados

---

## 8. Exemplos Práticos

### Teste de Página Completo

```typescript
// testes/unit/pages/ProjectDetails.spec.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mount, VueWrapper } from '@vue/test-utils'
import { createRouter, createWebHistory } from 'vue-router'
import ProjectDetails from 'src/pages/ProjectDetails.vue'
import * as projectDetailsService from 'src/services/project-details.service'
import api from 'src/services/api'

// Mock dos serviços
vi.mock('src/services/project-details.service', () => ({
  getProjectDetails: vi.fn(),
  getAvailableReleases: vi.fn(),
  getProjectMembers: vi.fn(),
}))

vi.mock('src/services/api', () => ({
  default: {
    get: vi.fn(),
    post: vi.fn(),
    put: vi.fn(),
    delete: vi.fn(),
  },
}))

// Mock do Quasar
const mockNotify = vi.fn()
vi.mock('quasar', () => ({
  useQuasar: () => ({
    notify: mockNotify,
  }),
}))

// Mock do Router
const mockRoute = {
  params: { projectId: '1' },
  query: {},
}

vi.mock('vue-router', async () => {
  const actual = await vi.importActual('vue-router')
  return {
    ...actual,
    useRoute: () => mockRoute,
    useRouter: () => ({
      push: vi.fn(),
    }),
  }
})

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/projects/:projectId', component: ProjectDetails },
  ],
})

describe('ProjectDetails', () => {
  let wrapper: VueWrapper<any>

  const mockProject = {
    id: 1,
    name: 'Projeto Teste',
    ownerId: 1,
    members: [
      { id: 1, name: 'Owner', email: 'owner@example.com', role: 'OWNER' },
      { id: 2, name: 'Member', email: 'member@example.com', role: 'TESTER' },
    ],
  }

  const mockCurrentUser = {
    id: 1,
    name: 'Owner',
    email: 'owner@example.com',
  }

  beforeEach(async () => {
    vi.mocked(projectDetailsService.getProjectDetails).mockResolvedValueOnce(mockProject)
    vi.mocked(api.get).mockResolvedValueOnce({ data: mockCurrentUser })

    wrapper = mount(ProjectDetails, {
      global: {
        plugins: [router],
        stubs: {
          'q-table': true,
          'q-btn': true,
          'q-dialog': true,
        },
      },
    })

    await wrapper.vm.$nextTick()
    await new Promise(resolve => setTimeout(resolve, 500))
  })

  it('deve carregar detalhes do projeto ao montar', async () => {
    expect(projectDetailsService.getProjectDetails).toHaveBeenCalledWith(1)
    expect(wrapper.vm.project).toEqual(mockProject)
  })

  it('deve remover membro com sucesso', async () => {
    vi.mocked(api.delete).mockResolvedValueOnce({ data: {} })

    await wrapper.vm.removeMember(mockProject.members[1])
    await wrapper.vm.$nextTick()

    expect(api.delete).toHaveBeenCalledWith('/projects/1/members/2')
    expect(mockNotify).toHaveBeenCalledWith({
      type: 'positive',
      message: 'Membro removido com sucesso!',
      position: 'top',
    })
  })
})
```

### Teste de Serviço Completo

```typescript
// testes/unit/services/project.service.spec.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import api from 'src/services/api'
import { projectService } from 'src/services/project.service'

vi.mock('src/services/api', () => ({
  default: {
    get: vi.fn(),
    post: vi.fn(),
  },
}))

describe('project.service', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  describe('createProject', () => {
    it('deve criar projeto com sucesso', async () => {
      const mockProject = {
        id: 1,
        ownerId: 1,
        name: 'Novo Projeto',
        description: 'Descrição do projeto',
        createdAt: '2024-01-01T00:00:00Z',
        updatedAt: '2024-01-01T00:00:00Z',
      }

      vi.mocked(api.post).mockResolvedValueOnce({ data: mockProject })

      const result = await projectService.createProject({
        name: 'Novo Projeto',
        description: 'Descrição do projeto',
      })

      expect(api.post).toHaveBeenCalledWith('/projects', {
        name: 'Novo Projeto',
        description: 'Descrição do projeto',
      })
      expect(result).toEqual(mockProject)
    })

    it('deve tratar erro de rede', async () => {
      vi.mocked(api.post).mockRejectedValueOnce(new Error('Network Error'))

      await expect(
        projectService.createProject({ name: 'Test' })
      ).rejects.toThrow('Network Error')
    })
  })

  describe('getProjectReleases', () => {
    it('deve buscar releases com sucesso', async () => {
      const mockReleases = ['2024-09', '2024-08', '2024-07']

      vi.mocked(api.get).mockResolvedValueOnce({ data: mockReleases })

      const result = await projectService.getProjectReleases(1)

      expect(api.get).toHaveBeenCalledWith('/projects/1/releases')
      expect(result).toEqual(mockReleases)
    })
  })
})
```

### Teste de Utilitário Completo

```typescript
// testes/unit/utils/helpers.spec.ts
import { describe, it, expect } from 'vitest'
import { getInitials, formatDate, getMemberColor } from 'src/utils/helpers'

describe('helpers.ts', () => {
  describe('getInitials', () => {
    it('deve retornar iniciais quando há duas palavras', () => {
      expect(getInitials('João Silva')).toBe('JS')
      expect(getInitials('Pedro Álvares Cabral')).toBe('PÁ')
    })

    it('deve retornar ? quando name é undefined', () => {
      expect(getInitials(undefined)).toBe('?')
    })

    it('deve retornar as duas primeiras letras quando há apenas uma palavra', () => {
      expect(getInitials('Maria')).toBe('MA')
    })
  })

  describe('formatDate', () => {
    it('deve formatar data corretamente', () => {
      const date = new Date('2024-01-15')
      expect(formatDate(date)).toBe('15/01/2024')
    })
  })

  describe('getMemberColor', () => {
    it('deve retornar cor correta para cada role', () => {
      expect(getMemberColor('OWNER')).toBe('purple')
      expect(getMemberColor('MANAGER')).toBe('blue')
      expect(getMemberColor('TESTER')).toBe('green')
    })
  })
})
```

---

## 9. Stubs e Mocks Comuns

### Stubs de Componentes Quasar

```typescript
const stubs = {
  'q-table': true,
  'q-btn': true,
  'q-dialog': true,
  'q-select': true,
  'q-input': true,
  'q-chip': true,
  'q-tooltip': true,
  'q-notify': true,
}

wrapper = mount(Component, {
  global: {
    stubs,
  },
})
```

### Mock de Composables Vue

```typescript
// Mock de useRoute
const mockRoute = {
  params: { projectId: '1' },
  query: {},
}

vi.mock('vue-router', async () => {
  const actual = await vi.importActual('vue-router')
  return {
    ...actual,
    useRoute: () => mockRoute,
  }
})

// Mock de useQuasar
vi.mock('quasar', () => ({
  useQuasar: () => ({
    notify: vi.fn(),
    dialog: vi.fn(),
  }),
}))
```

---

## 10. Tratamento de Erros

### Testes de Erro de Rede

```typescript
it('deve tratar erro de rede', async () => {
  vi.mocked(api.get).mockRejectedValueOnce(new Error('Network Error'))

  await expect(service.getData()).rejects.toThrow('Network Error')
})
```

### Testes de Erro HTTP

```typescript
it('deve tratar erro 401 (não autenticado)', async () => {
  const error = {
    response: {
      status: 401,
      data: { message: 'Não autenticado' },
    },
  }
  vi.mocked(api.get).mockRejectedValueOnce(error)

  await expect(service.getData()).rejects.toEqual(error)
})
```

### Testes de Notificações de Erro

```typescript
it('deve mostrar notificação de erro', async () => {
  vi.mocked(api.post).mockRejectedValueOnce(new Error('Erro ao criar'))

  await wrapper.vm.createItem()
  await wrapper.vm.$nextTick()

  expect(mockNotify).toHaveBeenCalledWith({
    type: 'negative',
    message: 'Erro ao criar',
    position: 'top',
  })
})
```

---

## 11. Conclusão

Esta documentação descreve a estratégia de testes implementada no frontend da plataforma de gerenciamento de testes. A abordagem combina:

- **Testes unitários** para componentes, serviços e utilitários
- **Mocks apropriados** para serviços externos, Quasar e Router
- **Isolamento rigoroso** para garantir reprodutibilidade
- **Cobertura abrangente** de interações, lifecycle hooks e tratamento de erros
- **Ambiente DOM simulado** (jsdom) para testes rápidos e confiáveis

A estrutura permite manutenção, escalabilidade e confiança na qualidade do código frontend.

<p align="center">
  <img src="https://github.com/Sommellier/Gerenciamento-de-teste/blob/main/docs/testes/Captura%20de%20tela%202025-11-08%20124759.png" alt="Figura 2 - Casos de uso do gerenciamento de projetos de teste" width="600">
</p>
<p align="center"><em>Figura 2 – Cenários de testes unitários do front-end</em></p>


