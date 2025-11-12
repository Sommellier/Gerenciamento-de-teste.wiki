# Ferramentas de Qualidade e Observabilidade

Este documento descreve as ferramentas de análise estática de código, segurança e monitoramento implementadas no projeto.

---

## 📊 1. Análise Estática de Código e Segurança

### 1.1. SonarCloud

**Ferramenta:** SonarCloud  
**Tipo:** Análise estática de código, qualidade e segurança  
**Status:** ✅ **Configurado e Ativo**

#### Descrição

O SonarCloud é uma plataforma de análise estática de código que identifica problemas de qualidade, bugs, vulnerabilidades de segurança e code smells. Ele analisa o código automaticamente a cada push ou pull request, fornecendo métricas de qualidade e sugestões de melhoria.

#### Configuração

**Arquivo de configuração:** `.github/workflows/sonar.yml`

**Organização:** `sommellier`  
**Projeto:** `Sommellier_Gerenciamento-de-teste`

#### Funcionalidades Implementadas

##### Backend (Node.js/TypeScript)

- ✅ **Análise de código TypeScript**
- ✅ **Detecção de bugs e vulnerabilidades**
- ✅ **Análise de segurança**
- ✅ **Code smells e duplicação de código**
- ✅ **Cobertura de testes integrada**
- ✅ **Métricas de qualidade (Technical Debt, Maintainability Rating)**

**Configuração Backend:**
```yaml
- SonarCloud Scan (backend)
  - Sources: src/
  - Tests: src/tests/
  - Coverage: coverage/lcov.info
  - Exclusions: **/*.d.ts, **/dist/**, **/migrations/**, **/prisma/**, src/tests/**
  - Language: TypeScript
```

##### Frontend (Vue.js/Quasar/TypeScript)

- ✅ **Análise de código TypeScript/Vue**
- ✅ **Detecção de bugs e vulnerabilidades**
- ✅ **Análise de segurança**
- ✅ **Code smells e duplicação de código**
- ✅ **Cobertura de testes integrada**

**Configuração Frontend:**
```yaml
- SonarCloud Scan (frontend)
  - Sources: src/
  - Tests: testes/unit/
  - Coverage: coverage/lcov.info
  - Exclusions: **/*.d.ts, **/node_modules/**, **/dist/**, **/.quasar/**, public/**, testes/**
  - Language: TypeScript
```

#### Integração com CI/CD

O SonarCloud está integrado ao pipeline CI/CD via GitHub Actions:

**Trigger:**
- Push para qualquer branch
- Pull Requests (abertura, sincronização, reabertura)

**Processo:**
1. Setup do ambiente (Node.js 20, PostgreSQL 15)
2. Instalação de dependências
3. Geração do Prisma Client
4. Setup do banco de dados
5. Execução de testes com cobertura
6. Análise SonarCloud (backend e frontend)

#### Métricas Analisadas

- **Bugs:** Problemas que podem causar comportamento incorreto
- **Vulnerabilidades:** Problemas de segurança
- **Code Smells:** Problemas de manutenibilidade
- **Cobertura de Testes:** Percentual de código coberto por testes
- **Duplicação:** Código duplicado
- **Technical Debt:** Tempo estimado para corrigir problemas
- **Maintainability Rating:** Classificação de manutenibilidade (A a E)

#### Acesso ao Dashboard

**URL:** https://sonarcloud.io/project/overview?id=Sommellier_Gerenciamento-de-teste

**Informações disponíveis:**
- Overview do projeto
- Issues (bugs, vulnerabilidades, code smells)
- Code coverage
- Duplicação de código
- Technical Debt
- Histórico de análises

#### Benefícios

1. **Qualidade de Código:** Identifica problemas antes de chegar à produção
2. **Segurança:** Detecta vulnerabilidades conhecidas
3. **Manutenibilidade:** Reduz dívida técnica e melhora a manutenibilidade
4. **Padronização:** Garante que o código siga boas práticas
5. **Feedback Contínuo:** Análise automática a cada commit

---

## 📈 2. Monitoramento e Observabilidade

### 2.1. New Relic

**Ferramenta:** New Relic  
**Tipo:** Application Performance Monitoring (APM) e Observabilidade  
**Status:** ✅ **Configurado e Funcionando**

#### Descrição

O New Relic é uma plataforma de observabilidade que fornece monitoramento em tempo real de aplicações, incluindo métricas de performance, rastreamento de erros, análise de transações e visualização de dependências.

#### Configuração

**Arquivo de configuração:** `backend/newrelic.js`  
**Import no código:** `backend/src/main.ts` (primeiro import)

**Nome da Aplicação:** `QAMANAGER` (configurável via `NEW_RELIC_APP_NAME`)

#### Funcionalidades Implementadas

##### Application Performance Monitoring (APM)

- ✅ **Throughput:** Requisições por minuto
- ✅ **Response Time:** Tempo de resposta médio e percentis
- ✅ **Error Rate:** Taxa de erros
- ✅ **Apdex Score:** Medida de satisfação do usuário (0 a 1)
- ✅ **Transaction Tracing:** Rastreamento detalhado de transações
- ✅ **Service Maps:** Visualização de dependências entre serviços

##### Error Tracking

- ✅ **Error Collection:** Coleta automática de erros
- ✅ **Error Analytics:** Análise de erros por tipo, frequência e impacto
- ✅ **Stack Traces:** Rastreamento completo de stack traces
- ✅ **Error Grouping:** Agrupamento inteligente de erros similares

##### Distributed Tracing

- ✅ **Distributed Tracing:** Rastreamento de requisições através de múltiplos serviços
- ✅ **Transaction Events:** Eventos de transação detalhados
- ✅ **Custom Events:** Eventos customizados para análise

##### Logs e Métricas

- ✅ **Structured Logging:** Logs estruturados
- ✅ **Custom Attributes:** Atributos customizados para contexto
- ✅ **Performance Metrics:** Métricas de performance em tempo real

#### Configuração de Segurança

O New Relic está configurado para proteger dados sensíveis:

**Headers excluídos:**
- Cookies
- Authorization
- Proxy-Authorization
- Headers customizados (x-*)

**Atributos excluídos:**
- Dados de autenticação
- Tokens de sessão
- Informações sensíveis

#### Variáveis de Ambiente

```env
NEW_RELIC_APP_NAME=QAMANAGER
NEW_RELIC_LICENSE_KEY=sua_license_key_aqui
NEW_RELIC_LOG_LEVEL=info
```

#### Integração no Código

**Arquivo:** `backend/src/main.ts`
```typescript
import 'newrelic'  // Primeiro import (obrigatório)
import 'dotenv/config'
import app from './server'
```

**Configuração:** `backend/newrelic.js`
- Configuração via variáveis de ambiente
- Desabilitado automaticamente em `NODE_ENV=test`
- Distributed tracing habilitado
- Error collection habilitado

#### Acesso ao Dashboard

**URL:** https://one.newrelic.com

**Navegação:**
1. Acesse: https://one.newrelic.com
2. Vá em: **APM & Services**
3. Selecione: **QAMANAGER**

#### Métricas Disponíveis

**Performance:**
- Throughput (req/min)
- Response Time (ms)
- Apdex Score
- Error Rate (%)

**Transações:**
- Lista de transações
- Tempo de resposta por transação
- Throughput por transação
- Erros por transação

**Erros:**
- Taxa de erros
- Tipos de erros
- Stack traces
- Frequência de erros

**Infraestrutura:**
- CPU usage
- Memory usage
- Database queries
- External services

#### Benefícios

1. **Visibilidade:** Monitoramento em tempo real da aplicação
2. **Performance:** Identificação de gargalos e otimizações
3. **Confiabilidade:** Detecção precoce de problemas
4. **Debugging:** Rastreamento detalhado de erros
5. **Análise:** Insights sobre uso e performance

#### Alertas (Configuráveis)

O New Relic permite configurar alertas para:
- Error rate acima de um threshold
- Response time acima de um threshold
- Apdex score abaixo de um threshold
- Throughput anormal
- Disponibilidade do serviço

---

## 🔄 Integração com CI/CD

Ambas as ferramentas estão integradas ao pipeline CI/CD:

### Fluxo de Integração

1. **Push/Pull Request** → GitHub Actions
2. **Execução de Testes** → Geração de cobertura
3. **Análise SonarCloud** → Análise de código e segurança
4. **Deploy** → Aplicação em produção
5. **Monitoramento New Relic** → Observabilidade em tempo real

### Benefícios da Integração

- ✅ **Feedback Contínuo:** Análise automática a cada commit
- ✅ **Qualidade Garantida:** Problemas detectados antes do deploy
- ✅ **Visibilidade:** Monitoramento contínuo em produção
- ✅ **Rastreabilidade:** Histórico completo de análises e métricas

---

## 📊 Resumo das Ferramentas

| Ferramenta | Tipo | Status | Finalidade |
|------------|------|--------|------------|
| **SonarCloud** | Análise Estática | ✅ Ativo | Qualidade de código, segurança, bugs |
| **New Relic** | Monitoramento | ✅ Ativo | Performance, erros, observabilidade |

---

## 🔗 Links Úteis

### SonarCloud
- **Dashboard:** https://sonarcloud.io/project/overview?id=Sommellier_Gerenciamento-de-teste
- **Documentação:** https://docs.sonarcloud.io/
- **Organização:** `sommellier`
- **Projeto:** `Sommellier_Gerenciamento-de-teste`

### New Relic
- **Dashboard:** https://one.newrelic.com
- **Documentação:** https://docs.newrelic.com/
- **Aplicação:** `QAMANAGER`
- **Tipo:** Node.js APM

---

## 📝 Notas Técnicas

### SonarCloud

- **Execução:** Automática via GitHub Actions
- **Frequência:** A cada push/PR
- **Cobertura:** Integrada com relatórios de teste
- **Custo:** Plano gratuito disponível para projetos open source

### New Relic

- **Overhead:** Baixo (~2-5% de performance)
- **Desabilitado em:** `NODE_ENV=test`
- **Custo:** Plano gratuito permanente disponível
- **License Key:** Configurada via variável de ambiente

---

## ✅ Requisitos Atendidos

Estas ferramentas atendem aos requisitos obrigatórios do projeto:

1. ✅ **Análise Estática:** SonarCloud configurado e ativo
2. ✅ **Monitoramento:** New Relic configurado e funcionando
3. ✅ **Integração CI/CD:** Ambas integradas ao pipeline
4. ✅ **Documentação:** Este documento

---

