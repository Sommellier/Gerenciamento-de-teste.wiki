# Documentação de Testes Cypress

## Índice

1. [Visão Geral](#visão-geral)
2. [Estrutura de Diretórios](#estrutura-de-diretórios)
3. [Configuração](#configuração)
4. [Tipos de Testes](#tipos-de-testes)
   - [Testes E2E (End-to-End)](#testes-e2e-end-to-end)
   - [Testes de API](#testes-de-api)
5. [Comandos Customizados](#comandos-customizados)
6. [Helpers](#helpers)
7. [Fixtures](#fixtures)
8. [Tags e Organização](#tags-e-organização)
9. [Execução dos Testes](#execução-dos-testes)
10. [Boas Práticas](#boas-práticas)

---

## Visão Geral

O projeto utiliza **Cypress** para testes automatizados, cobrindo tanto testes **End-to-End (E2E)** quanto testes de **API**. Os testes são organizados de forma modular, utilizando comandos customizados e helpers reutilizáveis para reduzir duplicação de código e facilitar a manutenção.

### Características Principais

- ✅ Testes E2E para fluxos completos da aplicação
- ✅ Testes de API para validação de endpoints
- ✅ Comandos customizados para ações comuns
- ✅ Helpers reutilizáveis para operações complexas
- ✅ Suporte a fixtures para dados de teste
- ✅ Tags para organização e execução seletiva
- ✅ Retry automático em modo de execução
- ✅ Captura de vídeos e screenshots em falhas

---

## Estrutura de Diretórios

```
cypress/
├── api/                          # Testes de API
│   ├── api/                      # Testes unitários de endpoints
│   │   ├── auth.cy.js
│   │   ├── ect.cy.js
│   │   ├── execution.cy.js
│   │   ├── invitation.cy.js
│   │   ├── member.cy.js
│   │   ├── package.cy.js
│   │   ├── profile.cy.js
│   │   ├── projects.cy.js
│   │   ├── scenario.cy.js
│   │   ├── server.cy.js
│   │   ├── upload.cy.js
│   │   └── users.cy.js
│   ├── edge-cases/               # Casos extremos
│   │   ├── estados.cy.js
│   │   ├── permissões.cy.js
│   │   └── validacoes-dados.cy.js
│   ├── integração/               # Testes de integração
│   │   ├── fluxo-anexo.cy.js
│   │   ├── fluxo-aprovacao.cy.js
│   │   ├── fluxo-bloqueio.cy.js
│   │   ├── fluxo-combinado.cy.js
│   │   ├── fluxo-completo.cy.js
│   │   ├── fluxo-convites.cy.js
│   │   ├── fluxo-criacaoBug.cy.js
│   │   └── fluxo-duplicacao.cy.js
│   ├── performance/              # Testes de performance
│   │   ├── busca.cy.js
│   │   ├── concorrencia.cy.js
│   │   ├── exportacao.cy.js
│   │   └── paginacao.cy.js
│   └── seguranca/                # Testes de segurança
│       ├── autenticacao.cy.js
│       ├── autorizacao.cy.js
│       ├── rate-limiting.cy.js
│       ├── sql-injection.cy.js
│       └── xss.cy.js
├── e2e/                          # Testes End-to-End
│   ├── auth/
│   │   └── registro-de-conta.cy.js
│   ├── cenarios/
│   │   ├── edicao-cenario.cy.js
│   │   ├── execucao-cenario.cy.js
│   │   └── gestao-cenario.cy.js
│   ├── pacote/
│   │   ├── acoes-pacote.cy.js
│   │   └── criação-de-pacote.cy.js
│   └── projeto/
│       ├── criação-de-projeto.cy.js
│       ├── gerenciamento-membros.cy.js
│       └── visualizacao-projeto.cy.js
├── fixtures/                     # Dados de teste
│   ├── example.json
│   └── testData.json
├── screenshots/                  # Screenshots de falhas
├── support/
│   ├── commands/                 # Comandos customizados
│   │   ├── auth.js
│   │   ├── bugs.js
│   │   ├── cenario.js
│   │   ├── membros.js
│   │   ├── pacotes.js
│   │   └── projetos.js
│   ├── e2e.js                    # Configuração de suporte E2E
│   └── helpers.js                # Funções auxiliares
└── videos/                       # Vídeos de execução
```

---

## Configuração

O arquivo `cypress.config.js` contém as configurações principais:

```javascript
{
  e2e: {
    baseUrl: 'http://localhost:9000',
    video: true,
    screenshotOnRunFailure: true,
    viewportWidth: 1280,
    viewportHeight: 720,
    defaultCommandTimeout: 10000,
    requestTimeout: 10000,
    responseTimeout: 10000,
    retries: {
      runMode: 2,    // 2 tentativas em execução via CLI
      openMode: 0    // Sem retry no modo interativo
    }
  }
}
```

### Variáveis de Ambiente

As variáveis de ambiente podem ser configuradas no arquivo `cypress.config.js` ou através de variáveis de ambiente do sistema:

- `API_URL`: URL base da API (padrão: `http://localhost:3000/api`)

---

## Tipos de Testes

### Testes E2E (End-to-End)

Os testes E2E simulam o comportamento real do usuário, testando fluxos completos da aplicação através da interface web.

#### Estrutura de um Teste E2E

```javascript
describe('Fluxo de criação de conta @regressao', () => {
  let testData;
  let uniqueEmail;

  beforeEach(() => {
    cy.fixture('testData').then((data) => {
      testData = data;
      uniqueEmail = Cypress.helpers.generateUniqueEmail(testData.testUser.emailBase);
    });
  });

  it('cria uma nova conta com sucesso e validar login', () => {
    cy.visit('/');
    cy.criarConta({
      nome: testData.testUser.nome,
      email: uniqueEmail,
      senha: testData.testUser.senha
    });

    cy.findByRole('heading', { name: /Bem-vindo de volta!/i }).should('be.visible');
    cy.login({ email: uniqueEmail, senha: testData.testUser.senha });
    cy.url().should('include', '/dashboard');
    
    cy.deleçãoDeConta();
  });
});
```

#### Categorias de Testes E2E

1. **Autenticação** (`e2e/auth/`)
   - Registro de conta
   - Login/Logout
   - Recuperação de senha
   - Alteração de senha
   - Sessão expirada

2. **Projetos** (`e2e/projeto/`)
   - Criação de projeto
   - Visualização de projeto
   - Gerenciamento de membros

3. **Pacotes** (`e2e/pacote/`)
   - Criação de pacote
   - Edição de pacote
   - Exclusão de pacote
   - Ações em pacotes

4. **Cenários** (`e2e/cenarios/`)
   - Gestão de cenários
   - Edição de cenários
   - Execução de cenários

### Testes de API

Os testes de API validam diretamente os endpoints do backend, sem passar pela interface web.

#### Estrutura de um Teste de API

```javascript
describe('API - Autenticação', () => {
  const API_BASE_URL = Cypress.env('API_URL') || 'http://localhost:3000/api'
  let testUser = {
    email: '',
    password: 'SenhaSegura123',
    name: 'Test User'
  }

  before(() => {
    const uniqueEmail = `test-${Date.now()}@test.com`
    testUser.email = uniqueEmail
    
    cy.request({
      method: 'POST',
      url: `${API_BASE_URL}/register`,
      body: {
        name: testUser.name,
        email: testUser.email,
        password: testUser.password
      }
    })
  })

  it('deve fazer login com credenciais válidas', () => {
    cy.request({
      method: 'POST',
      url: `${API_BASE_URL}/login`,
      body: {
        email: testUser.email,
        password: testUser.password
      }
    }).then((response) => {
      expect(response.status).to.eq(200)
      expect(response.body).to.have.property('accessToken')
      expect(response.body.accessToken).to.be.a('string')
    })
  })
})
```

#### Categorias de Testes de API

1. **Testes Unitários de Endpoints** (`api/api/`)
   - `auth.cy.js` - Autenticação e autorização
   - `projects.cy.js` - Gerenciamento de projetos
   - `package.cy.js` - Gerenciamento de pacotes
   - `scenario.cy.js` - Gerenciamento de cenários
   - `execution.cy.js` - Execução de testes
   - `invitation.cy.js` - Convites
   - `member.cy.js` - Membros
   - `profile.cy.js` - Perfil do usuário
   - `upload.cy.js` - Upload de arquivos
   - `users.cy.js` - Gerenciamento de usuários
   - `ect.cy.js` - ECT (Equivalence Class Testing)
   - `server.cy.js` - Health check do servidor

2. **Testes de Integração** (`api/integração/`)
   - Fluxos completos entre múltiplos endpoints
   - Validação de dependências entre recursos
   - Testes de fluxos de negócio complexos

3. **Casos Extremos** (`api/edge-cases/`)
   - Validação de estados limites
   - Testes de permissões
   - Validação de dados inválidos

4. **Performance** (`api/performance/`)
   - Testes de busca e paginação
   - Testes de concorrência
   - Testes de exportação de dados

5. **Segurança** (`api/seguranca/`)
   - Autenticação e autorização
   - Rate limiting
   - SQL Injection
   - XSS (Cross-Site Scripting)

<p align="center">
  <img src="https://github.com/Sommellier/Gerenciamento-de-teste/blob/teste/docs/testes/execucao-cenario.cy.js.gif?raw=true" alt="Figura 1 - Exemplo de teste automatizado" width="600">
</p>
<p align="center"><em>Figura 1 – Cenários de testes unitários do back-end</em></p>

---

## Comandos Customizados

Os comandos customizados encapsulam ações comuns, tornando os testes mais legíveis e fáceis de manter.

### Comandos de Autenticação (`support/commands/auth.js`)

#### `cy.criarConta({ nome, email, senha })`

Cria uma nova conta de usuário.

```javascript
cy.criarConta({
  nome: 'João Silva',
  email: 'joao@example.com',
  senha: 'SenhaSegura123'
})
```

#### `cy.login({ email, senha })`

Realiza login na aplicação.

```javascript
cy.login({
  email: 'joao@example.com',
  senha: 'SenhaSegura123'
})
```

#### `cy.deleçãoDeConta()`

Deleta a conta do usuário logado.

```javascript
cy.deleçãoDeConta()
```

### Comandos de Projetos (`support/commands/projetos.js`)

#### `cy.criarProjeto(nome, descricao)`

Cria um novo projeto.

```javascript
cy.criarProjeto('Meu Projeto', 'Descrição do projeto')
```

#### `cy.validarCriacaoProjeto(nome, descricao)`

Valida que um projeto foi criado com sucesso.

```javascript
cy.validarCriacaoProjeto('Meu Projeto', 'Descrição do projeto')
```

#### `cy.acessarDetalhesProjeto(nome)`

Acessa os detalhes de um projeto específico.

```javascript
cy.acessarDetalhesProjeto('Meu Projeto')
```

### Comandos de Pacotes (`support/commands/pacotes.js`)

#### `cy.criarPacote(nomePacote, descricaoPacote)`

Cria um novo pacote de testes.

```javascript
cy.criarPacote('Pacote de Testes', 'Descrição do pacote')
```

#### `cy.validarCriacaoPacote(nomePacote)`

Valida que um pacote foi criado com sucesso.

```javascript
cy.validarCriacaoPacote('Pacote de Testes')
```

#### `cy.editarPacote(nomePacote)`

Edita um pacote existente.

```javascript
cy.editarPacote('Pacote de Testes')
```

#### `cy.deletarPacote(nomePacote)`

Deleta um pacote.

```javascript
cy.deletarPacote('Pacote de Testes')
```

#### `cy.acessarDetalhesPacote(nomePacote)`

Acessa os detalhes de um pacote específico.

```javascript
cy.acessarDetalhesPacote('Pacote de Testes')
```

### Comandos de Cenários (`support/commands/cenario.js`)

#### `cy.criarCenario(titulo, descricao)`

Cria um novo cenário de teste.

```javascript
cy.criarCenario('Cenário de Teste', 'Descrição do cenário')
```

#### `cy.validarCriacaoCenario(titulo)`

Valida que um cenário foi criado com sucesso.

```javascript
cy.validarCriacaoCenario('Cenário de Teste')
```

#### `cy.adicionarEtapaCenario(acao, resultadoEsperado)`

Adiciona uma etapa a um cenário.

```javascript
cy.adicionarEtapaCenario('Clicar no botão', 'Botão deve ser clicado')
```

### Comandos de Membros (`support/commands/membros.js`)

Comandos para gerenciar membros de projetos.

### Comandos de Bugs (`support/commands/bugs.js`)

Comandos para gerenciar bugs reportados.

---

## Helpers

Os helpers são funções auxiliares reutilizáveis disponíveis globalmente através de `Cypress.helpers`.

### `generateUniqueEmail(baseEmail)`

Gera um email único para testes, evitando conflitos.

```javascript
const uniqueEmail = Cypress.helpers.generateUniqueEmail('teste@gmail.com')
// Retorna: teste+1234567890-123456@gmail.com
```

### `getTomorrowDay()`

Retorna o dia do mês de amanhã, útil para seleção de datas.

```javascript
const diaAmanha = Cypress.helpers.getTomorrowDay()
// Retorna: 15 (se hoje é dia 14)
```

### `selectRandomFromQSelect(labelRegex)`

Seleciona uma opção aleatória de um QSelect (Quasar) pelo label.

```javascript
Cypress.helpers.selectRandomFromQSelect(/tipo \*/i)
```

### `pickFromQSelect(labelRegex, which)`

Seleciona uma opção específica de um QSelect.

```javascript
// Seleciona a primeira opção
Cypress.helpers.pickFromQSelect(/prioridade \*/i, 'first')

// Seleciona a última opção
Cypress.helpers.pickFromQSelect(/prioridade \*/i, 'last')

// Seleciona uma opção aleatória
Cypress.helpers.pickFromQSelect(/prioridade \*/i, 'random')

// Seleciona por índice
Cypress.helpers.pickFromQSelect(/prioridade \*/i, 2)
```

---

## Fixtures

Os fixtures são arquivos JSON que contêm dados de teste reutilizáveis.

### `testData.json`

```json
{
  "credentials": {
    "email": "Luizteste@gmail.com",
    "senha": "Segredo123"
  },
  "testUser": {
    "nome": "Luiz Quase Lucas Teste",
    "emailBase": "Luizteste@gmail.com",
    "senha": "Segredo123"
  },
  "project": {
    "baseName": "Meu projeto",
    "baseDescription": "Descrição de projeto para teste automatizado"
  },
  "invalidCredentials": {
    "email": "email_invalido@teste.com",
    "senha": "senha_errada"
  }
}
```

### Uso de Fixtures

```javascript
beforeEach(() => {
  cy.fixture('testData').then((data) => {
    testData = data;
    uniqueEmail = Cypress.helpers.generateUniqueEmail(data.testUser.emailBase);
  });
});
```

---

## Tags e Organização

Os testes podem ser organizados usando tags no nome do describe ou it.

### Tag `@regressao`

Testes marcados com `@regressao` são testes de regressão que devem ser executados regularmente.

```javascript
describe('Fluxo de criação de conta @regressao', () => {
  // ...
})
```

### Executando Testes por Tag

```bash
# Executar apenas testes de regressão
npx cypress run --grep "@regressao"
```

---

## Execução dos Testes

### Modo Interativo (Cypress UI)

```bash
npx cypress open
```

Abre a interface gráfica do Cypress, permitindo selecionar e executar testes individualmente.

### Modo Headless (CLI)

```bash
# Executar todos os testes
npx cypress run

# Executar testes E2E
npx cypress run --spec "cypress/e2e/**/*.cy.js"

# Executar testes de API
npx cypress run --spec "cypress/api/**/*.cy.js"

# Executar testes com tag específica
npx cypress run --grep "@regressao"

# Executar testes em navegador específico
npx cypress run --browser chrome
npx cypress run --browser firefox
npx cypress run --browser edge
```

### Executar Teste Específico

```bash
npx cypress run --spec "cypress/e2e/auth/registro-de-conta.cy.js"
```

### Variáveis de Ambiente

```bash
# Definir URL da API
CYPRESS_API_URL=http://localhost:3000/api npx cypress run
```

---

## Boas Práticas

### 1. Uso de Data Attributes

Sempre use `data-cy` para seletores de elementos, evitando seletores frágeis baseados em classes CSS ou estrutura HTML.

```javascript
// ✅ Bom
cy.get('[data-cy="btn-submit-login"]').click()

// ❌ Ruim
cy.get('.btn-primary').click()
```

### 2. Isolamento de Testes

Cada teste deve ser independente e não depender de outros testes. Use `beforeEach` e `afterEach` para setup e cleanup.

```javascript
beforeEach(() => {
  // Setup: criar dados necessários
  cy.criarConta({ nome, email, senha })
})

afterEach(() => {
  // Cleanup: remover dados de teste
  cy.deleçãoDeConta()
})
```

### 3. Geração de Dados Únicos

Sempre gere dados únicos (emails, nomes, etc.) para evitar conflitos entre execuções.

```javascript
const uniqueEmail = Cypress.helpers.generateUniqueEmail('teste@gmail.com')
```

### 4. Timeouts Adequados

Use timeouts apropriados para operações que podem demorar.

```javascript
cy.get('[data-cy="element"]', { timeout: 10000 }).should('be.visible')
```

### 5. Validações Explícitas

Sempre valide o estado esperado após ações importantes.

```javascript
cy.criarProjeto('Meu Projeto', 'Descrição')
cy.validarCriacaoProjeto('Meu Projeto', 'Descrição')
```

### 6. Uso de Comandos Customizados

Prefira comandos customizados para ações repetitivas, tornando os testes mais legíveis.

```javascript
// ✅ Bom
cy.criarConta({ nome, email, senha })

// ❌ Ruim
cy.get('[data-cy="btn-link-register"]').click()
cy.get('[data-cy="input-name-register"]').type(nome)
cy.get('[data-cy="input-email-register"]').type(email)
// ...
```

### 7. Organização de Testes

Organize os testes em suites lógicas usando `describe` blocks.

```javascript
describe('Gestão de Cenário', () => {
  describe('Validações de Edição', () => {
    it('deve validar campos obrigatórios', () => {
      // ...
    })
  })

  describe('Exclusão de Cenário', () => {
    it('deve excluir cenário da lista', () => {
      // ...
    })
  })
})
```

### 8. Limpeza de Dados

Sempre limpe os dados criados durante os testes para evitar poluição do ambiente.

```javascript
it('teste que cria dados', () => {
  // Criar dados
  cy.criarProjeto('Projeto Teste', 'Descrição')
  
  // Executar teste
  // ...
  
  // Limpar dados
  cy.deletarProjeto('Projeto Teste')
})
```

### 9. Tratamento de Assíncronismo

O Cypress gerencia assíncronismo automaticamente, mas é importante entender como funciona.

```javascript
// ✅ Bom - Cypress aguarda automaticamente
cy.get('[data-cy="element"]').should('be.visible').click()

// ❌ Ruim - Não funciona como esperado
cy.get('[data-cy="element"]').then($el => {
  $el.click() // Pode falhar se elemento não estiver pronto
})
```

### 10. Logs e Debugging

Use `cy.log()` para adicionar informações úteis nos logs e `cy.pause()` para debugar.

```javascript
cy.log('Criando projeto de teste')
cy.criarProjeto('Projeto Teste', 'Descrição')

// Para debug (remover antes de commit)
// cy.pause()
```

---

## Troubleshooting

### Problemas Comuns

#### 1. Elemento não encontrado

**Problema**: `Timed out retrying: Expected to find element: [data-cy="..."]`

**Soluções**:
- Verificar se o elemento existe na página
- Aumentar o timeout: `cy.get('[data-cy="..."]', { timeout: 15000 })`
- Verificar se a página carregou completamente: `cy.url().should('include', '/dashboard')`

#### 2. Teste falhando intermitentemente

**Problema**: Teste passa algumas vezes e falha outras.

**Soluções**:
- Adicionar waits explícitos: `cy.wait(1000)`
- Usar `should()` para aguardar condições: `cy.get('[data-cy="..."]').should('be.visible')`
- Verificar race conditions e adicionar sincronização adequada

#### 3. Dados duplicados

**Problema**: Erro ao criar usuário/projeto porque já existe.

**Soluções**:
- Usar `generateUniqueEmail()` para emails
- Adicionar timestamp/random aos nomes: `${nome} ${Date.now()}`
- Limpar dados após cada teste

#### 4. Timeout em requisições de API

**Problema**: `CypressError: Timed out after waiting 10000ms`

**Soluções**:
- Aumentar `requestTimeout` no `cypress.config.js`
- Verificar se a API está rodando
- Verificar se a URL está correta

---

## Recursos Adicionais

- [Documentação Oficial do Cypress](https://docs.cypress.io/)
- [Best Practices do Cypress](https://docs.cypress.io/guides/references/best-practices)
- [Cypress Testing Library](https://testing-library.com/cypress)

