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

## CI/CD no GitHub (sem PR)
**Integração Contínua (CI)** — dispara **a cada push**:
- Lint (estilo de código) e testes (unit, integração e, quando aplicável, E2E).  
- Geração de relatórios de cobertura.  
- Envio da análise para o **Sonar** e leitura do **Quality Gate**.

**Entrega/Deploy Contínuo (CD)** — apenas se:
1. **Build verde** (lint + testes passando).  
2. **Cobertura ≥ 80%** (quando configurado como gate do job).  
3. **Quality Gate do Sonar aprovado** (se configurado para quebrar build).

> Opcional: **smoke test** pós‐deploy para validar rotas/saúde do app no ambiente.

---

## Rastreabilidade leve (o que foi testado)
- Casos de teste nomeados por **módulo/fluxo** (ex.: `auth`, `projetos`, `relatorios`).  
- Commits mencionam **fluxo afetado** e, quando útil, o cenário validado.  
- Artefatos do pipeline registram a execução (relatórios, prints E2E, etc.).

---

## Como contribuir (modo push direto)
1. **Antes de subir:** rode os testes localmente e verifique a cobertura.  
2. **Durante o desenvolvimento:** escreva/ajuste testes junto da implementação.  
3. **Depois do push:** confira o pipeline e o Sonar; se algo falhar, corrija e faça novo push.

---

## Política de bugs e regressões
- Registrar **passos para reproduzir** e **impacto**.  
- Criar/ajustar um **teste que falha** reproduzindo o problema, aplicar a correção e garantir build verde.  
- Monitorar reincidências para priorizar melhorias estruturais.

---

## Roadmap de melhoria contínua
- Elevar cobertura acima de **80%** nos módulos críticos.  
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
"""
<p align="center">
  <img src="https://github.com/Sommellier/Gerenciamento-de-teste/blob/main/docs/testes/Captura%20de%20tela%202025-11-02%20121738.png" alt="Figura 2 - Casos de uso do gerenciamento de projetos de teste" width="600">
</p>
<p align="center"><em>Figura 2 – Casos de uso do gerenciamento de projetos de teste</em></p>
