# Especificação Técnica

A especificação técnica é uma parte essencial no desenvolvimento de sistemas, pois fornece uma descrição detalhada dos aspectos operacionais e estruturais de um projeto. O principal objetivo é assegurar que todos os envolvidos no processo de desenvolvimento tenham uma compreensão clara dos requisitos, das tecnologias que serão utilizadas, dos fluxos de trabalho e das decisões de design que guiarão a implementação da solução proposta.

# Requisitos do Tema Proposto

O sistema deverá contemplar os seguintes requisitos:

Protocolos:

- HTTP/HTTPS: Comunicação entre cliente e servidor.
- RESTful API: Estrutura de requisições entre frontend e backend.
- JWT (JSON Web Token): Autenticação segura para acesso de usuários autenticados.

Funcionalidades Principais:

- Criação e organização de cenários de teste.
- Associação de cenários a requisitos ou módulos do sistema.
- Atribuição de responsáveis e status (ex: Pendente, Em Execução, Aprovado, Reprovado).
- Upload de evidências (print, vídeo, documentos).
- Geração de relatórios por status, por testador ou por funcionalidade.
- Dashboard com métricas e indicadores de qualidade.

Procedimentos:

1. Realiza cadastro e login no sistema.
2. Cria um projeto ou seleciona um existente.
3. Adiciona cenários de teste com título, descrição, pré-condições, passos e dados esperados.
4. Atribui testadores responsáveis.
5. Registra a execução do teste com status e evidências.
6. Visualiza resultados, métricas e relatórios.
7. Edita, exclui ou duplica cenários conforme necessidade.

Formatos de Dados:

- Cenários de teste: JSON (frontend/backend) com estrutura contendo campos como título, descrição, requisitos vinculados, status e evidências.
- Evidências: Arquivos .jpg, .png, .pdf.
- Exportação: Relatórios gerados em PDF.
- Banco de dados relacional (PostgreSQL): Armazenamento seguro de usuários, projetos, cenários, execuções e evidências.

Módulos do Sistema

- Frontend (Vue.js + Quasar): Interface responsiva com foco em usabilidade e performance.
- Backend (Node.js + Express): API RESTful com endpoints para autenticação, gerenciamento de projetos e cenários.
- Armazenamento de Arquivos: Evidências serão armazenadas em serviço externo.
- Banco de Dados (PostgreSQL): Estrutura relacional para dados persistentes.

# Listas de requisitos

Requisitos Funcionais (RF):


| Código | Descrição                                                                                                          |
|--------|--------------------------------------------------------------------------------------------------------------------|
| RF01   | O sistema deve permitir que o usuário se cadastre com e-mail e senha.                                              |
| RF02   | O sistema deve permitir que o usuário faça login com suas credenciais.                                             |
| RF03   | O sistema deve permitir a recuperação e alteração de senha pelo usuário.                                           |
| RF04   | O sistema deve permitir que o usuário crie e gerencie projetos de teste.                                           |
| RF05   | O sistema deve permitir a criação de cenários de teste com título, descrição, passos e resultados esperados.       |
| RF06   | O sistema deve permitir a associação de cenários a requisitos ou funcionalidades.                                  |
| RF07   | O sistema deve permitir o upload de evidências (imagens e arquivos).                                               |
| RF08   | O sistema deve permitir a atribuição de responsáveis pelos testes.                                                 |
| RF09   | O sistema deve registrar o resultado da execução de cada cenário (aprovado, reprovado, pendente).                  |
| RF10   | O sistema deve manter um histórico de execuções por cenário.                                                       |
| RF11   | O sistema deve permitir comentários ou anotações em cada cenário ou execução.                                      |
| RF12   | O sistema deve gerar relatórios com filtros por status, responsável ou projeto.                                    |
| RF13   | O sistema deve permitir a exportação dos relatórios em formato PDF.                                                |
| RF14   | O sistema deve permitir a exclusão e edição de cenários e execuções.                                               |
| RF15   | O sistema deve listar os projetos e cenários criados pelo usuário.                                                 |

Requisitos Não-Funcionais (NRF):

| Código | Requisito Não-Funcional                                                                                           |
|--------|-------------------------------------------------------------------------------------------------------------------|
| RNF01  | O sistema deve ter uma interface web responsiva.                                                                  |
| RNF02  | As informações do usuário e senhas devem ser armazenadas de forma criptografada.                                  |
| RNF03  | As evidências de teste devem ser armazenadas com integridade e associadas corretamente aos cenários.              |
| RNF04  | O sistema deve garantir segurança nas APIs, com autenticação JWT e validação dos dados.                           |

# Representação dos Requisitos

Para complementar a especificação dos requisitos funcionais, foram elaborados diagramas de casos de uso que representam visualmente as interações entre os usuários (atores) e o sistema. Esses diagramas ajudam a identificar de forma clara as funcionalidades esperadas, facilitando a validação com stakeholders e a organização do desenvolvimento. Cada caso de uso reflete um requisito funcional descrito anteriormente, como cadastro de usuários, criação de cenários de teste, upload de evidências e geração de relatórios.

Os casos de uso estão divididos em 5 diagramas

<p align="center">
  <img src="https://raw.githubusercontent.com/Sommellier/Gerenciamento-de-teste/main/docs/casos_de_usos/casos_de_uso_login.png" alt="Figura 1 - Casos de uso de cadastro, login e recuperação de senha" width="600">
</p>
<p align="center"><em>Figura 1 – Casos de uso do cadastro, login e alteração de senha</em></p>

O diagrama de casos de uso acima representa as funcionalidades relacionadas à autenticação de usuários na plataforma de testes QA. Ele inclui as ações principais disponíveis para o ator "Usuário", como cadastrar uma nova conta, realizar login no sistema e recuperar ou alterar a senha, estando alinhado com os requisitos funcionais RF01, RF02 e RF03.





