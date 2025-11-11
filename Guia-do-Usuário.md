# Guia do Usuário - QA Test Manager

Bem-vindo ao **QA Test Manager**, uma plataforma completa para gerenciamento de testes de qualidade de software. Este guia irá ajudá-lo a utilizar todas as funcionalidades da aplicação.

## 📋 Índice

- [Acesso à Plataforma](#acesso-à-plataforma)
- [Primeiros Passos](#primeiros-passos)
- [Dashboard](#dashboard)
- [Gerenciamento de Projetos](#gerenciamento-de-projetos)
- [Cenários de Teste](#cenários-de-teste)
- [Pacotes de Teste](#pacotes-de-teste)
- [Execução de Testes](#execução-de-testes)
- [Gerenciamento de Bugs](#gerenciamento-de-bugs)
- [Membros e Convites](#membros-e-convites)
- [Perfil do Usuário](#perfil-do-usuário)
- [Permissões e Roles](#permissões-e-roles)
- [Dúvidas Frequentes](#dúvidas-frequentes)

---

## Acesso à Plataforma

### URL de Acesso

Acesse a plataforma através do endereço fornecido pelo administrador:
- **URL**: `https://seu-dominio.com` (ou URL fornecida)

### Requisitos do Navegador

A plataforma funciona melhor nos seguintes navegadores:
- ✅ Google Chrome (recomendado)
- ✅ Mozilla Firefox
- ✅ Microsoft Edge
- ✅ Safari
- ⚠️ Internet Explorer não é suportado

### Primeiro Acesso

Se você ainda não possui uma conta, será necessário:
1. **Registrar-se** na plataforma, ou
2. **Aceitar um convite** enviado por um membro do projeto

---

## Primeiros Passos

### 1. Registro de Nova Conta

1. Acesse a página de **Registro** (`/register`)
2. Preencha os campos:
   - **Nome completo**: Seu nome completo
   - **Email**: Seu endereço de email (será usado para login)
   - **Senha**: Mínimo de 8 caracteres
   - **Confirmar senha**: Digite a senha novamente
3. Clique em **Registrar**
4. Você será redirecionado para a página de login

### 2. Login

1. Acesse a página de **Login** (`/login`)
2. Informe:
   - **Email**: Seu email cadastrado
   - **Senha**: Sua senha
3. Clique em **Entrar**
4. Você será redirecionado para o **Dashboard**

### 3. Recuperação de Senha

Se você esqueceu sua senha:

1. Na página de login, clique em **Esqueci minha senha**
2. Informe seu email cadastrado
3. Você receberá um email com instruções para redefinir a senha
4. Siga as instruções do email para criar uma nova senha

---

## Dashboard

O **Dashboard** é a página inicial após o login e oferece uma visão geral da plataforma.

### Funcionalidades do Dashboard

- **Ver Projetos**: Acesse a lista de todos os projetos
- **Criar Projeto**: Crie um novo projeto de testes
- **Ver Convites**: Visualize e gerencie convites recebidos

### Navegação

Use o menu lateral (ou superior em dispositivos móveis) para navegar entre as seções:
- 🏠 **Dashboard**
- 📁 **Projetos**
- 📧 **Convites**
- 👤 **Perfil**

---

## Gerenciamento de Projetos

### Criar um Novo Projeto

1. No **Dashboard**, clique em **Criar Projeto**, ou
2. Acesse **Projetos** → **Criar Projeto**
3. Preencha os campos:
   - **Nome do Projeto**: Nome identificador do projeto
   - **Descrição**: Descrição detalhada do projeto (opcional)
4. Clique em **Criar Projeto**
5. Você será redirecionado para a página de detalhes do projeto

> **Nota**: O criador do projeto automaticamente recebe a role de **OWNER**.

### Visualizar Projetos

1. Acesse **Projetos** no menu
2. Você verá uma lista de todos os projetos aos quais tem acesso
3. Clique em um projeto para ver seus detalhes

### Detalhes do Projeto

Na página de detalhes do projeto, você pode:

- **Ver informações**: Nome, descrição, data de criação
- **Gerenciar membros**: Adicionar/remover membros e gerenciar roles
- **Criar cenários**: Adicionar novos cenários de teste
- **Criar pacotes**: Organizar cenários em pacotes
- **Ver cenários**: Listar todos os cenários do projeto
- **Editar projeto**: Modificar nome e descrição (apenas OWNER)
- **Excluir projeto**: Remover o projeto (apenas OWNER)

### Editar Projeto

1. Na página de detalhes do projeto, clique em **Editar**
2. Modifique os campos desejados
3. Clique em **Salvar**

> **Permissão**: Apenas o **OWNER** pode editar o projeto.

### Excluir Projeto

1. Na página de detalhes do projeto, clique em **Excluir**
2. Confirme a exclusão
3. ⚠️ **Atenção**: Esta ação é irreversível e excluirá todos os dados do projeto

> **Permissão**: Apenas o **OWNER** pode excluir o projeto.

---

## Cenários de Teste

### Criar um Cenário

1. Acesse o projeto desejado
2. Clique em **Criar Cenário** ou acesse **Cenários** → **Novo Cenário**
3. Preencha os campos:
   - **Título**: Título do cenário de teste
   - **Descrição**: Descrição detalhada
   - **Tipo**: 
     - **Funcional**: Teste de funcionalidade
     - **Regressão**: Teste de regressão
     - **Smoke**: Teste rápido de fumaça
     - **E2E**: Teste end-to-end
   - **Prioridade**: Baixa, Média, Alta ou Crítica
   - **Ambiente**: DEV, QA, STAGING ou PROD
   - **Pré-condições**: Condições necessárias antes de executar
   - **Passos**: Passos detalhados do teste
   - **Resultado Esperado**: O que deve acontecer
4. Clique em **Criar Cenário**

### Visualizar Cenários

1. No projeto, acesse **Cenários**
2. Você verá uma lista de todos os cenários
3. Use os filtros para buscar por:
   - Tipo
   - Prioridade
   - Status
   - Ambiente

### Detalhes do Cenário

Na página de detalhes do cenário, você pode:

- **Ver informações completas**: Todos os dados do cenário
- **Editar cenário**: Modificar informações (apenas MANAGER/OWNER)
- **Executar cenário**: Iniciar execução do teste
- **Ver histórico**: Histórico de execuções
- **Adicionar evidências**: Anexar imagens/documentos

### Editar Cenário

1. Na página de detalhes do cenário, clique em **Editar**
2. Modifique os campos desejados
3. Clique em **Salvar**

> **Permissão**: Apenas **MANAGER** e **OWNER** podem editar cenários.

### Duplicar Cenário

Para criar uma cópia de um cenário existente:

1. Na página de detalhes do cenário, clique em **Duplicar**
2. Um novo cenário será criado com o título original seguido de "(Cópia)"
3. Todos os dados serão copiados:
   - Descrição
   - Tipo e prioridade
   - Tags
   - Passos do teste
   - Responsáveis (testador e aprovador)
4. O status será resetado para **CREATED**

> **Nota**: A duplicação é útil para criar variações de cenários similares ou reutilizar estruturas de teste.

### Associar Cenário a Requisitos ou Módulos

Ao criar ou editar um cenário, você pode associá-lo a:

- **Módulo**: Módulo ou funcionalidade do sistema (ex: "Autenticação", "Pagamentos")
- **Requisitos**: IDs de requisitos relacionados (ex: "REQ-001", "REQ-002")
- **Ambiente**: Ambiente onde o teste será executado (DEV, QA, STAGING, PROD)

Essas informações ajudam na rastreabilidade e organização dos testes.

---

## Pacotes de Teste

Pacotes de teste agrupam cenários relacionados para execução e aprovação em conjunto.

### Criar um Pacote

1. No projeto, clique em **Criar Pacote**
2. Preencha os campos:
   - **Nome do Pacote**: Nome identificador
   - **Descrição**: Descrição do pacote
   - **Data de Execução**: Data planejada para execução
3. Clique em **Criar Pacote**
4. Após criar, você poderá adicionar cenários ao pacote

### Adicionar Cenários ao Pacote

1. Na página de detalhes do pacote, clique em **Adicionar Cenários**
2. Selecione os cenários desejados
3. Clique em **Adicionar**

### Detalhes do Pacote

Na página de detalhes do pacote, você pode:

- **Ver informações**: Nome, descrição, status
- **Ver cenários**: Lista de cenários no pacote
- **Executar pacote**: Executar todos os cenários do pacote
- **Ver métricas**: Estatísticas de execução
- **Aprovar/Reprovar**: Aprovar ou reprovar o pacote (apenas APPROVER/OWNER)
- **Editar pacote**: Modificar informações (apenas MANAGER/OWNER)
- **Excluir pacote**: Remover o pacote (apenas MANAGER/OWNER)

### Status do Pacote

Os pacotes podem ter os seguintes status:

- **CRIADO**: Pacote criado, aguardando execução
- **EM_TESTE**: Execução em andamento
- **EXECUTADO**: Execução concluída
- **APROVADO**: Aprovado pelo approver
- **REPROVADO**: Reprovado pelo approver
- **CONCLUÍDO**: Processo finalizado
- **PASSED**: Todos os cenários passaram
- **FAILED**: Algum cenário falhou

---

## Execução de Testes

### Executar um Cenário Individual

1. Acesse o **Detalhes do Cenário**
2. Clique em **Executar Cenário**
3. Para cada passo do cenário:
   - Marque como **Passou** ✅ ou **Falhou** ❌
   - Adicione **Comentários** (opcional)
   - Faça **Upload de Evidências** (imagens/documentos)
4. Ao finalizar todos os passos, clique em **Finalizar Execução**
5. O status do cenário será atualizado automaticamente

### Executar um Pacote Completo

1. Acesse o **Detalhes do Pacote**
2. Clique em **Executar Pacote**
3. Execute cada cenário do pacote (seguindo o processo acima)
4. O status do pacote será atualizado conforme a execução

### Adicionar Evidências

Durante a execução, você pode adicionar evidências:

1. No passo desejado, clique em **Adicionar Evidência**
2. Selecione uma imagem ou documento
3. A evidência será anexada ao passo
4. Você pode adicionar múltiplas evidências por passo

> **Formatos aceitos**: JPG, PNG ou PDF
> **Tamanho máximo**: 5MB por arquivo (para evidências de passos)

### Comentários

Você pode adicionar comentários em qualquer passo:

1. Clique em **Adicionar Comentário**
2. Digite seu comentário
3. Clique em **Salvar**

Os comentários são visíveis para todos os membros do projeto.

---

## Gerenciamento de Bugs

### Criar um Bug

Durante a execução de um cenário, se encontrar um problema:

1. No passo onde encontrou o bug, clique em **Reportar Bug**
2. Preencha os campos:
   - **Título**: Título do bug
   - **Descrição**: Descrição detalhada do problema
   - **Severidade**: 
     - **Baixa**: Problema menor
     - **Média**: Problema moderado
     - **Alta**: Problema significativo
     - **Crítica**: Problema bloqueante
   - **Status**: 
     - **Aberto**: Bug recém-reportado
     - **Em Progresso**: Sendo corrigido
     - **Resolvido**: Corrigido
     - **Fechado**: Finalizado
3. **Anexar arquivos** (opcional): Screenshots, logs, etc.
4. Clique em **Criar Bug**

### Visualizar Bugs

1. No projeto, acesse **Bugs** ou
2. No cenário, veja os bugs relacionados
3. Use filtros para buscar por:
   - Severidade
   - Status
   - Cenário relacionado

### Gerenciar Bugs

Na página de detalhes do bug, você pode:

- **Ver informações**: Todos os dados do bug
- **Editar bug**: Modificar informações
- **Alterar status**: Atualizar o status do bug
- **Adicionar anexos**: Anexar mais arquivos
- **Excluir bug**: Remover o bug (apenas criador/OWNER)

---

## Membros e Convites

### Convidar Membros

1. No projeto, acesse **Membros** ou **Gerenciar Membros**
2. Clique em **Convidar Membro**
3. Preencha:
   - **Email**: Email do usuário a ser convidado
   - **Role**: 
     - **TESTER**: Pode executar testes e reportar bugs
     - **MANAGER**: Pode criar/editar cenários e pacotes
     - **APPROVER**: Pode aprovar/reprovar pacotes
4. Clique em **Enviar Convite**
5. O usuário receberá um email com o convite

> **Permissão**: Apenas **OWNER** e **MANAGER** podem convidar membros.
> **Nota**: MANAGER não pode convidar para OWNER ou MANAGER.

### Gerenciar Convites Enviados

1. No projeto, acesse **Convites**
2. Você verá todos os convites enviados com seus status:
   - **PENDENTE**: Aguardando resposta
   - **ACEITO**: Convite aceito
   - **RECUSADO**: Convite recusado
   - **EXPIRADO**: Convite expirado
3. Você pode **Cancelar** convites pendentes

### Aceitar Convites Recebidos

1. Acesse **Convites** no menu principal
2. Você verá todos os convites recebidos
3. Para cada convite:
   - Veja o **Projeto** e a **Role** oferecida
   - Clique em **Aceitar** ou **Recusar**
4. Ao aceitar, você terá acesso ao projeto com a role especificada

### Gerenciar Membros do Projeto

1. No projeto, acesse **Membros**
2. Você verá a lista de todos os membros com suas roles
3. Para cada membro, você pode:
   - **Alterar Role**: Modificar a permissão do membro
   - **Remover**: Remover o membro do projeto

> **Permissão**: Apenas **OWNER** pode alterar roles e remover membros.

---

## Perfil do Usuário

### Acessar Perfil

1. Clique no seu **nome/avatar** no menu
2. Selecione **Perfil**

### Editar Perfil

1. Na página de perfil, clique em **Editar**
2. Você pode modificar:
   - **Nome**: Seu nome completo
   - **Email**: Seu endereço de email
   - **Avatar**: Foto de perfil (upload de imagem)
3. Clique em **Salvar**

### Alterar Senha

1. Na página de perfil, clique em **Alterar Senha**
2. Preencha:
   - **Senha Atual**: Sua senha atual
   - **Nova Senha**: Nova senha (mínimo 8 caracteres)
   - **Confirmar Nova Senha**: Confirme a nova senha
3. Clique em **Salvar**

### Excluir Conta

1. Na página de perfil, clique em **Excluir Conta**
2. Confirme a exclusão
3. ⚠️ **Atenção**: Esta ação é irreversível

---

## Permissões e Roles

A plataforma utiliza um sistema de roles (funções) para controlar permissões. Cada membro do projeto possui uma role que define o que ele pode fazer.

### Roles Disponíveis

#### 🟢 OWNER (Proprietário)
- **Permissões**: Todas as permissões
- **Pode**: Criar, editar, excluir projetos; gerenciar membros; todas as operações

#### 🟡 ADMIN (Administrador)
- **Permissões**: Todas as permissões
- **Pode**: Todas as operações (similar ao OWNER)

#### 🔵 MANAGER (Gerente)
- **Permissões**:
  - Ver projetos
  - Criar/editar/excluir pacotes
  - Criar/editar/excluir cenários
  - Executar cenários
  - Criar bugs
  - Comentar
  - Fazer upload de evidências
  - Alterar status de cenários
- **Não pode**: Gerenciar membros (convidar para OWNER/MANAGER), excluir projetos

#### 🟠 TESTER (Testador)
- **Permissões**:
  - Ver projetos
  - Executar cenários
  - Criar bugs
  - Comentar
  - Fazer upload de evidências
- **Não pode**: Criar/editar cenários ou pacotes

#### 🟣 APPROVER (Aprovador)
- **Permissões**:
  - Ver projetos
  - Comentar
  - Aprovar/reprovar pacotes
  - Alterar status de cenários
- **Não pode**: Executar testes, criar bugs

### Matriz de Permissões

| Ação | OWNER | ADMIN | MANAGER | TESTER | APPROVER |
|------|-------|-------|---------|--------|----------|
| Criar projeto | ✅ | ✅ | ❌ | ❌ | ❌ |
| Editar projeto | ✅ | ✅ | ❌ | ❌ | ❌ |
| Excluir projeto | ✅ | ✅ | ❌ | ❌ | ❌ |
| Gerenciar membros | ✅ | ✅ | ⚠️* | ❌ | ❌ |
| Criar cenário | ✅ | ✅ | ✅ | ❌ | ❌ |
| Editar cenário | ✅ | ✅ | ✅ | ❌ | ❌ |
| Executar teste | ✅ | ✅ | ✅ | ✅ | ❌ |
| Criar bug | ✅ | ✅ | ✅ | ✅ | ❌ |
| Aprovar pacote | ✅ | ✅ | ❌ | ❌ | ✅ |
| Comentar | ✅ | ✅ | ✅ | ✅ | ✅ |

\* MANAGER pode convidar apenas para TESTER e APPROVER

---

## Dúvidas Frequentes

### Como faço para resetar minha senha?

1. Na página de login, clique em **Esqueci minha senha**
2. Informe seu email
3. Verifique sua caixa de entrada e siga as instruções

### Posso alterar minha role em um projeto?

Não. Apenas o **OWNER** do projeto pode alterar roles dos membros.

### Quantos projetos posso criar?

Não há limite de projetos que você pode criar.

### Posso executar o mesmo cenário várias vezes?

Sim! Cada execução cria um novo registro no histórico.

### O que acontece se eu excluir um projeto?

⚠️ **Atenção**: A exclusão é **irreversível**. Todos os dados serão perdidos:
- Cenários
- Pacotes
- Execuções
- Bugs
- Evidências
- Histórico

### Como faço para adicionar múltiplas evidências?

Durante a execução, você pode adicionar quantas evidências quiser clicando em **Adicionar Evidência** em cada passo.

### Posso exportar os resultados dos testes?

Sim! Na página de detalhes do pacote, você pode:
- Exportar para CSV
- Gerar relatório em PDF

### O que fazer se não recebi o email de convite?

1. Verifique sua caixa de spam
2. Verifique se o email está correto
3. Peça para o OWNER reenviar o convite

### Posso ter diferentes roles em projetos diferentes?

Sim! Cada projeto é independente. Você pode ser TESTER em um projeto e MANAGER em outro.

### Há limite de tamanho para uploads?

Sim. Os limites variam conforme o tipo de arquivo:
- **Evidências de passos**: Máximo **5MB** por arquivo (formatos: JPG, PNG, PDF)
- **Anexos de bugs**: Máximo **10MB** por arquivo (formatos: PDF, DOC, DOCX, PPT, PPTX, XLS, XLSX)

---

## Dicas e Boas Práticas

### 📝 Criação de Cenários

- Seja **específico** nos passos
- Defina **resultados esperados** claros
- Use **pré-condições** quando necessário
- Organize por **tipo** e **prioridade**

### 🧪 Execução de Testes

- **Siga os passos** na ordem
- **Documente** problemas encontrados
- **Adicione evidências** sempre que possível
- **Comente** observações importantes

### 🐛 Reportagem de Bugs

- Seja **descritivo** no título e descrição
- Use a **severidade correta**
- **Anexe screenshots** quando possível
- **Atualize o status** conforme o progresso

### 👥 Trabalho em Equipe

- **Comunique-se** através de comentários
- **Respeite as permissões** de cada role
- **Colabore** na execução de pacotes grandes
- **Revise** antes de aprovar pacotes

---

## Suporte

Se você encontrar problemas ou tiver dúvidas:

1. **Consulte este guia** primeiro
2. **Entre em contato** com o OWNER do projeto
3. **Verifique os logs** (se tiver acesso administrativo)
4. **Reporte bugs** através da plataforma

---

**Última atualização**: Janeiro 2025

**Versão da Plataforma**: 1.0.0

