# Referências Técnicas - QA Test Manager

Este documento lista todas as tecnologias, frameworks, ferramentas e serviços utilizados no desenvolvimento, teste e publicação da plataforma QA Test Manager.

## Índice

- [Linguagens de Programação](#linguagens-de-programação)
- [Backend](#backend)
- [Frontend](#frontend)
- [Banco de Dados](#banco-de-dados)
- [Autenticação e Segurança](#autenticação-e-segurança)
- [Testes](#testes)
- [Build e Deploy](#build-e-deploy)
- [Ferramentas de Desenvolvimento](#ferramentas-de-desenvolvimento)
- [Versionamento e CI/CD](#versionamento-e-cicd)
- [Serviços e Plataformas](#serviços-e-plataformas)
- [Bibliotecas e Utilitários](#bibliotecas-e-utilitários)

---

## Linguagens de Programação

### TypeScript
- **Versão**: 5.8.3 (Backend) / 5.9.2 (Frontend)
- **Uso**: Linguagem principal do projeto
- **Documentação**: https://www.typescriptlang.org/
- **Motivo**: Type safety, melhor desenvolvimento e manutenção

### JavaScript
- **Uso**: Configurações, scripts e testes E2E
- **Versão**: ES2022+ (compatível com Node.js 18+)

---

## Backend

### Node.js
- **Versão**: >= 18.18 (requerido: >= 18.18)
- **Uso**: Runtime do servidor
- **Documentação**: https://nodejs.org/
- **Motivo**: Ambiente JavaScript server-side, grande ecossistema

### Express.js
- **Versão**: 5.1.0
- **Uso**: Framework web para API REST
- **Documentação**: https://expressjs.com/
- **Motivo**: Framework minimalista e flexível para APIs

### TypeScript (Backend)
- **Versão**: 5.8.3
- **Uso**: Compilação do código TypeScript para JavaScript
- **Configuração**: `tsconfig.json`

---

## Frontend

### Vue.js
- **Versão**: 3.5.21
- **Uso**: Framework JavaScript para interface do usuário
- **Documentação**: https://vuejs.org/
- **Motivo**: Framework reativo, fácil de aprender e escalável

### Quasar Framework
- **Versão**: 2.18.2
- **Uso**: Framework Vue.js com componentes Material Design
- **Documentação**: https://quasar.dev/
- **Motivo**: Componentes prontos, responsivo, Material Design

### Vue Router
- **Versão**: 4.5.1
- **Uso**: Roteamento SPA (Single Page Application)
- **Documentação**: https://router.vuejs.org/

### Vite
- **Versão**: 6.3.6
- **Uso**: Build tool e dev server
- **Documentação**: https://vitejs.dev/
- **Motivo**: Build rápido, HMR (Hot Module Replacement)

### TypeScript (Frontend)
- **Versão**: 5.9.2
- **Uso**: Type safety no frontend
- **Configuração**: `tsconfig.json` e `tsconfig.test.json`

---

## Banco de Dados

### PostgreSQL
- **Versão**: >= 12 (recomendado: 15+)
- **Uso**: Banco de dados relacional principal
- **Documentação**: https://www.postgresql.org/
- **Motivo**: Open source, robusto, ACID compliance

### Prisma ORM
- **Versão**: 6.8.2
- **Uso**: ORM (Object-Relational Mapping) e migrations
- **Documentação**: https://www.prisma.io/
- **Motivo**: Type-safe, migrations automáticas, Prisma Studio

### Prisma Client
- **Versão**: 6.8.2
- **Uso**: Cliente gerado para acesso ao banco de dados
- **Geração**: `npx prisma generate`

---

## Autenticação e Segurança

### JSON Web Token (JWT)
- **Biblioteca**: jsonwebtoken 9.0.2
- **Uso**: Autenticação stateless
- **Documentação**: https://jwt.io/
- **Tipos**: @types/jsonwebtoken 9.0.9

### bcrypt
- **Versão**: 6.0.0
- **Uso**: Hash de senhas
- **Documentação**: https://www.npmjs.com/package/bcrypt
- **Tipos**: @types/bcrypt 5.0.2
- **Motivo**: Algoritmo de hash seguro para senhas

### Helmet
- **Versão**: 8.1.0
- **Uso**: Middleware de segurança HTTP
- **Documentação**: https://helmetjs.github.io/
- **Motivo**: Proteção contra vulnerabilidades comuns

### CORS
- **Versão**: 2.8.5
- **Uso**: Cross-Origin Resource Sharing
- **Documentação**: https://github.com/expressjs/cors
- **Tipos**: @types/cors 2.8.18

### express-rate-limit
- **Versão**: 8.1.0
- **Uso**: Rate limiting (proteção contra DDoS e brute force)
- **Documentação**: https://github.com/express-rate-limit/express-rate-limit

### express-validator
- **Versão**: 7.2.1
- **Uso**: Validação e sanitização de dados
- **Documentação**: https://express-validator.github.io/

---

## Testes

### Jest (Backend)
- **Versão**: 29.7.0
- **Uso**: Framework de testes unitários e de integração
- **Documentação**: https://jestjs.io/
- **Configuração**: `jest.config.ts`
- **Tipos**: @types/jest 29.5.14

### ts-jest
- **Versão**: 29.3.4
- **Uso**: Preset TypeScript para Jest
- **Documentação**: https://kulshekhar.github.io/ts-jest/

### Supertest
- **Versão**: 7.1.4
- **Uso**: Testes de integração HTTP
- **Documentação**: https://github.com/visionmedia/supertest
- **Tipos**: @types/supertest 6.0.3

### Vitest (Frontend)
- **Versão**: 2.1.8
- **Uso**: Framework de testes para Vue.js
- **Documentação**: https://vitest.dev/
- **Configuração**: `vitest.config.ts`

### @vue/test-utils
- **Versão**: 2.4.6
- **Uso**: Utilitários para testes de componentes Vue
- **Documentação**: https://test-utils.vuejs.org/

### Cypress
- **Uso**: Testes end-to-end (E2E)
- **Documentação**: https://www.cypress.io/
- **Configuração**: `cypress.config.js`
- **Motivo**: Testes E2E completos da aplicação

### Coverage Tools
- **Backend**: Jest coverage (lcov, text-summary)
- **Frontend**: @vitest/coverage-v8 2.1.8
- **Uso**: Análise de cobertura de código

---

## Build e Deploy

### TypeScript Compiler
- **Uso**: Compilação do código TypeScript
- **Comando**: `tsc -p tsconfig.json`

### Vite Build
- **Uso**: Build do frontend para produção
- **Comando**: `npm run build`
- **Output**: `dist/spa/`

### PM2
- **Uso**: Gerenciador de processos Node.js em produção
- **Documentação**: https://pm2.keymetrics.io/
- **Motivo**: Manter aplicação rodando, auto-restart, logs

### Nginx
- **Uso**: Web server e reverse proxy
- **Documentação**: https://nginx.org/
- **Motivo**: Servir frontend estático, proxy para API, SSL

### Let's Encrypt / Certbot
- **Uso**: Certificados SSL gratuitos
- **Documentação**: https://letsencrypt.org/
- **Motivo**: HTTPS em produção

---

## Ferramentas de Desenvolvimento

### ESLint
- **Versão**: 9.14.0 (Frontend)
- **Uso**: Linter para JavaScript/TypeScript
- **Plugins**:
  - eslint-plugin-vue 9.30.0
  - @vue/eslint-config-typescript 14.4.0
  - @vue/eslint-config-prettier 10.1.0
- **Configuração**: `eslint.config.js`

### Prettier
- **Versão**: 3.3.3
- **Uso**: Formatador de código
- **Documentação**: https://prettier.io/

### ts-node-dev
- **Versão**: 2.0.0
- **Uso**: Desenvolvimento com hot reload
- **Documentação**: https://github.com/wclr/ts-node-dev

### dotenv / dotenv-cli
- **Versões**: 17.2.0 / 8.0.0
- **Uso**: Gerenciamento de variáveis de ambiente
- **Documentação**: https://github.com/motdotla/dotenv

### cross-env
- **Versão**: 7.0.3
- **Uso**: Variáveis de ambiente cross-platform
- **Documentação**: https://github.com/kentcdodds/cross-env

---

## Versionamento e CI/CD

### Git
- **Uso**: Controle de versão
- **Documentação**: https://git-scm.com/

### GitHub
- **Uso**: Repositório remoto e colaboração
- **Documentação**: https://github.com/
- **Features**: Issues, Pull Requests, Actions

### GitHub Actions
- **Uso**: CI/CD (Continuous Integration/Continuous Deployment)
- **Documentação**: https://docs.github.com/en/actions
- **Workflows**: 
  - SonarCloud analysis
  - Testes automatizados

### SonarCloud
- **Uso**: Análise de qualidade de código
- **Documentação**: https://sonarcloud.io/
- **Motivo**: Code smells, bugs, vulnerabilidades, cobertura

---

## Serviços e Plataformas

### AWS (Amazon Web Services)
- **Uso**: Hospedagem do servidor (EC2)
- **Documentação**: https://aws.amazon.com/
- **Serviços utilizados**:
  - EC2 (Elastic Compute Cloud) - Servidor virtual
  - (Potencialmente S3 para armazenamento de arquivos)

### Vercel
- **Uso**: Deploy alternativo do frontend
- **Documentação**: https://vercel.com/
- **Configuração**: `vercel.json`

### Gmail / SMTP
- **Uso**: Envio de emails (convites, recuperação de senha)
- **Biblioteca**: Nodemailer
- **Documentação**: https://nodemailer.com/

### New Relic
- **Ferramenta:** New Relic
- **Tipo:** Application Performance Monitoring (APM) e Observabilidade
- **Documentação:**https://docs.newrelic.com/pt

---

## Bibliotecas e Utilitários

### Upload e Manipulação de Arquivos

#### Multer
- **Versão**: 2.0.2
- **Uso**: Upload de arquivos (multipart/form-data)
- **Documentação**: https://github.com/expressjs/multer
- **Tipos**: @types/multer 2.0.0

#### Sharp
- **Versão**: 0.34.4
- **Uso**: Processamento de imagens
- **Documentação**: https://sharp.pixelplumbing.com/
- **Tipos**: @types/sharp 0.31.1

#### file-type
- **Versão**: 21.0.0
- **Uso**: Detecção de tipo de arquivo
- **Documentação**: https://github.com/sindresorhus/file-type

### Geração de Relatórios

#### PDFKit
- **Versão**: 0.17.2
- **Uso**: Geração de relatórios em PDF
- **Documentação**: https://pdfkit.org/
- **Tipos**: @types/pdfkit 0.17.3

#### json2csv (implícito)
- **Uso**: Exportação de dados para CSV
- **Documentação**: https://github.com/zemirco/json2csv

### Comunicação

#### Axios
- **Versão**: 1.9.0 (Frontend)
- **Uso**: Cliente HTTP para requisições à API
- **Documentação**: https://axios-http.com/

#### Nodemailer
- **Versão**: 7.0.3
- **Uso**: Envio de emails
- **Documentação**: https://nodemailer.com/
- **Tipos**: @types/nodemailer 6.4.17

### Logging

#### Morgan
- **Versão**: 1.10.0
- **Uso**: Logger HTTP middleware
- **Documentação**: https://github.com/expressjs/morgan
- **Tipos**: @types/morgan 1.9.9

### Visualização de Dados (Frontend)

#### ApexCharts
- **Versão**: 5.3.5
- **Uso**: Gráficos e visualizações
- **Documentação**: https://apexcharts.com/

#### vue3-apexcharts
- **Versão**: 1.8.0
- **Uso**: Wrapper Vue 3 para ApexCharts
- **Documentação**: https://github.com/apexcharts/vue3-apexcharts

#### Chart.js
- **Versão**: 4.5.0
- **Uso**: Gráficos alternativos
- **Documentação**: https://www.chartjs.org/

### Utilitários TypeScript

#### @types/node
- **Versão**: 22.15.24 (Backend) / 20.19.13 (Frontend)
- **Uso**: Tipos TypeScript para Node.js

#### @types/express
- **Versão**: 5.0.2
- **Uso**: Tipos TypeScript para Express

#### @types/pg
- **Versão**: 8.11.6
- **Uso**: Tipos TypeScript para PostgreSQL
- **Biblioteca**: pg 8.11.3

#### vue-tsc
- **Versão**: 2.2.12
- **Uso**: Type checking para Vue.js
- **Documentação**: https://github.com/vuejs/language-tools

### Build Tools

#### @quasar/app-vite
- **Versão**: 2.1.0
- **Uso**: CLI do Quasar com Vite
- **Documentação**: https://quasar.dev/

#### @quasar/extras
- **Versão**: 1.17.0
- **Uso**: Ícones e fontes extras do Quasar

#### vite-plugin-checker
- **Versão**: 0.9.0
- **Uso**: Type checking durante desenvolvimento
- **Documentação**: https://github.com/fi3ework/vite-plugin-checker

#### vite-tsconfig-paths
- **Versão**: 5.1.4
- **Uso**: Resolução de paths do tsconfig no Vite
- **Documentação**: https://github.com/aleclarson/vite-tsconfig-paths

#### @vitejs/plugin-vue
- **Versão**: 6.0.1
- **Uso**: Plugin Vue para Vite
- **Documentação**: https://github.com/vuejs/core/tree/main/packages/vite-plugin-vue

### Testes (Utilitários)

#### jest-silent-reporter
- **Versão**: 0.6.0
- **Uso**: Reporter silencioso para Jest
- **Documentação**: https://github.com/rickhanlonii/jest-silent-reporter

#### happy-dom
- **Versão**: 15.11.6
- **Uso**: DOM implementation para testes
- **Documentação**: https://github.com/capricorn86/happy-dom

#### jsdom
- **Versão**: 25.0.1
- **Uso**: DOM implementation alternativa
- **Documentação**: https://github.com/jsdom/jsdom

#### @vitest/ui
- **Versão**: 2.1.8
- **Uso**: Interface gráfica para Vitest
- **Documentação**: https://vitest.dev/guide/ui.html

### CSS e Estilização

#### Autoprefixer
- **Versão**: 10.4.2
- **Uso**: Adiciona prefixos CSS automaticamente
- **Documentação**: https://github.com/postcss/autoprefixer

#### Material Icons
- **Uso**: Ícones Material Design (via Quasar)
- **Documentação**: https://fonts.google.com/icons

#### Roboto Font
- **Uso**: Fonte Material Design (via Quasar)
- **Documentação**: https://fonts.google.com/specimen/Roboto

---

## Versões e Compatibilidade

### Node.js
- **Backend**: >= 18.18 (recomendado: 20+)
- **Frontend**: ^28 || ^26 || ^24 || ^22 || ^20 || ^18

### npm
- **Mínimo**: >= 6.13.4

### PostgreSQL
- **Mínimo**: >= 12
- **Recomendado**: 15+

### Navegadores Suportados
- Google Chrome 115+
- Mozilla Firefox 115+
- Safari 14+
- Microsoft Edge (baseado em Chromium)

---

## Estrutura de Dependências

### Backend (`backend/package.json`)
- **Total de dependências**: 29
- **Total de devDependencies**: 6
- **Gerenciador**: npm

### Frontend (`frontend/quasar-project/package.json`)
- **Total de dependências**: 15
- **Total de devDependencies**: 11
- **Gerenciador**: npm

---

## Links Úteis

### Documentação Oficial
- [Node.js](https://nodejs.org/)
- [Express.js](https://expressjs.com/)
- [Vue.js](https://vuejs.org/)
- [Quasar Framework](https://quasar.dev/)
- [Prisma](https://www.prisma.io/)
- [PostgreSQL](https://www.postgresql.org/)
- [TypeScript](https://www.typescriptlang.org/)

### Ferramentas de Desenvolvimento
- [Vite](https://vitejs.dev/)
- [Jest](https://jestjs.io/)
- [Vitest](https://vitest.dev/)
- [Cypress](https://www.cypress.io/)

### Serviços
- [AWS](https://aws.amazon.com/)
- [Vercel](https://vercel.com/)
- [GitHub](https://github.com/)
- [SonarCloud](https://sonarcloud.io/)

---

## Notas de Desenvolvimento

### Ambiente de Desenvolvimento
- **IDE recomendado**: VS Code
- **Extensões úteis**:
  - ESLint
  - Prettier
  - Vue Language Features (Volar)
  - Prisma
  - TypeScript

### Comandos Principais

#### Backend
```bash
npm run dev          # Desenvolvimento com hot reload
npm run build        # Build para produção
npm run test         # Executar testes
npm run test:coverage # Testes com cobertura
npm start            # Iniciar em produção
```

#### Frontend
```bash
npm run dev          # Desenvolvimento
npm run build        # Build para produção
npm run test         # Executar testes
npm run test:coverage # Testes com cobertura
```

#### Banco de Dados
```bash
npm run prisma:generate  # Gerar Prisma Client
npm run prisma:migrate  # Aplicar migrações
npm run prisma:studio   # Abrir Prisma Studio
```

---


