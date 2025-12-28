# 📄 Plano de Testes — Sistema de Gerenciamento de Tarefas (Task Management System)

## 1. Introdução
Este documento descreve o **Plano de Testes** do **Sistema de Gerenciamento de Tarefas**, com foco em validar se as funcionalidades atendem aos requisitos funcionais definidos pelas user stories e critérios de aceitação.  
O objetivo é fornecer um guia claro de **cenários/casos de teste** que possam ser executados (manual ou futuramente automatizados), garantindo rastreabilidade e qualidade.

> **Observação:** este plano foi elaborado de forma **conceitual** (QA), não exigindo que a aplicação esteja implementada para a validação dos cenários.

---

## 2. Objetivos
- Verificar se o usuário consegue **criar tarefas** com os campos obrigatórios e opcionais.
- Verificar se o usuário consegue **marcar tarefas como concluídas** e **desmarcar** (retornar para pendente).
- Garantir que o sistema reflita claramente o **status** das tarefas e registre **data e hora** de conclusão.
- Documentar **10 casos de teste**, sendo **5 para cada user story**.

---

## 3. Escopo
Este plano de testes contempla:
- **Criação de tarefas** (título obrigatório, descrição e prazo opcionais)
- **Conclusão/retorno** de tarefas (pendente ↔ concluída)
- **Exibição e organização básica** das listas de tarefas (pendentes e concluídas)

Fora do escopo:
- Testes automatizados executáveis (step definitions, pipeline CI/CD)
- Testes de segurança (OWASP, autenticação/autorização)
- Testes de performance e carga (tempo de resposta, estresse)

---

## 4. Requisitos Funcionais

### RF001 — Criação de Tarefa
O sistema deve permitir que o usuário crie uma nova tarefa informando:
- **Título (obrigatório)**
- **Descrição (opcional)**
- **Prazo (opcional)**  
Após a criação, a tarefa deve aparecer na lista de **tarefas pendentes**.

### RF002 — Conclusão e Retorno de Tarefa
O sistema deve permitir que o usuário:
- Marque uma tarefa como **concluída**  
- **Registre automaticamente** a data e hora de conclusão  
- **Desmarque** uma tarefa concluída, retornando para **pendente**  
A interface deve refletir claramente o status (pendente/concluída) e as listas correspondentes.

---

## 5. User Stories

### US01 — Adicionar tarefa
**Como** um usuário,  
**Quero** poder adicionar uma nova tarefa ao sistema,  
**Para** organizar e priorizar minhas atividades.

**Critérios de aceitação (resumo):**
- Opção clara para adicionar tarefa
- Título descritivo (obrigatório)
- Descrição opcional
- Prazo configurável
- Tarefa criada deve aparecer em **pendentes**

### US02 — Concluir tarefa
**Como** um usuário,  
**Quero** poder marcar uma tarefa como concluída,  
**Para** acompanhar meu progresso e manter a lista atualizada.

**Critérios de aceitação (resumo):**
- Opção clara para marcar como concluída
- Ao concluir, mover para seção/lista de concluídas
- Permitir desmarcar (voltar para pendente)
- Registrar data/hora automaticamente
- Interface deve refletir claramente o status

---

## 6. Casos de Teste (10 cenários)

> **Padrão de escrita:** Given/When/Then (Dado/Quando/Então) em estilo BDD, seguindo o modelo didático de QA.

---

### Caso de Teste 01 — Criar tarefa com título e prazo (sucesso)
**User Story:** US01  
**Funcionalidade:** Criação de Tarefa (RF001)  
**Cenário:** Criar tarefa com campos mínimos e prazo

**Dado que** o usuário acessou o sistema  
**Quando** ele informa um **título válido** para a tarefa  
**E** define um **prazo** para conclusão  
**E** confirma a criação  
**Então** a tarefa deve ser criada com status **“pendente”**  
**E** a tarefa deve aparecer na lista de tarefas pendentes

**Dados de entrada (exemplo):**
- Título: “Estudar Qualidade de Software”
- Prazo: “30/06/2025”
- Descrição: (vazio)

**Resultado esperado:**
- Tarefa criada com sucesso
- Status inicial: pendente
- Tarefa listada em “Pendentes”

---

### Caso de Teste 02 — Criar tarefa com descrição opcional (sucesso)
**User Story:** US01  
**Funcionalidade:** Criação de Tarefa (RF001)  
**Cenário:** Criar tarefa preenchendo descrição

**Dado que** o usuário acessou o sistema  
**Quando** ele informa um título válido  
**E** adiciona uma **descrição detalhada**  
**E** confirma a criação  
**Então** a tarefa deve ser criada com sucesso  
**E** a descrição deve ser armazenada e exibida ao visualizar a tarefa

**Dados de entrada (exemplo):**
- Título: “Entregar atividade de QA”
- Descrição: “Criar plano de testes e cenários em Gherkin”
- Prazo: (vazio)

**Resultado esperado:**
- Tarefa criada com sucesso
- Descrição associada corretamente à tarefa

---

### Caso de Teste 03 — Impedir criação de tarefa sem título (falha esperada)
**User Story:** US01  
**Funcionalidade:** Criação de Tarefa (RF001)  
**Cenário:** Validar campo obrigatório

**Dado que** o usuário acessou o sistema  
**Quando** ele tenta criar uma tarefa **sem informar o título**  
**Então** o sistema deve exibir uma mensagem de erro/validação  
**E** a tarefa **não** deve ser criada

**Dados de entrada (exemplo):**
- Título: (vazio)
- Descrição: “Qualquer”
- Prazo: “30/06/2025”

**Resultado esperado:**
- Bloqueio da criação
- Mensagem clara (“Título é obrigatório”, por exemplo)

---

### Caso de Teste 04 — Criar tarefa sem prazo (sucesso)
**User Story:** US01  
**Funcionalidade:** Criação de Tarefa (RF001)  
**Cenário:** Prazo opcional

**Dado que** o usuário acessou o sistema  
**Quando** ele informa um título válido  
**E** não define prazo  
**E** confirma a criação  
**Então** a tarefa deve ser criada com sucesso  
**E** o prazo deve permanecer vazio/indefinido  
**E** a tarefa deve aparecer como **pendente**

**Dados de entrada (exemplo):**
- Título: “Organizar tarefas do dia”
- Prazo: (vazio)

**Resultado esperado:**
- Criação bem-sucedida
- Prazo ausente não impede criação

---

### Caso de Teste 05 — Exibir tarefa recém-criada em pendentes (sucesso)
**User Story:** US01  
**Funcionalidade:** Listagem pós-criação (RF001)  
**Cenário:** Confirmação de visibilidade

**Dado que** o usuário criou uma nova tarefa com sucesso  
**Então** a tarefa deve ser exibida imediatamente na lista de tarefas pendentes  
**E** deve ser possível identificá-la pelo título

**Resultado esperado:**
- Tarefa visível em “Pendentes”
- Título exibido corretamente

---

## ======================
## User Story 02 (Concluir)
## ======================

### Caso de Teste 06 — Marcar tarefa como concluída (sucesso)
**User Story:** US02  
**Funcionalidade:** Conclusão de Tarefa (RF002)  
**Cenário:** Concluir tarefa pendente

**Dado que** existe uma tarefa com status **pendente**  
**Quando** o usuário marca a tarefa como concluída  
**Então** o status deve ser alterado para **“concluída”**  
**E** a tarefa deve ser movida para a lista/seção de tarefas concluídas

**Resultado esperado:**
- Status atualizado
- Tarefa removida de pendentes e exibida em concluídas

---

### Caso de Teste 07 — Registrar data e hora ao concluir tarefa (sucesso)
**User Story:** US02  
**Funcionalidade:** Registro de conclusão (RF002)  
**Cenário:** Auditoria básica

**Dado que** existe uma tarefa pendente  
**Quando** o usuário marca a tarefa como concluída  
**Então** o sistema deve registrar automaticamente a **data e hora da conclusão**

**Resultado esperado:**
- Campo “concluída_em” (ou equivalente) preenchido automaticamente
- Data/hora coerentes com o momento da ação

---

### Caso de Teste 08 — Interface reflete claramente o status (sucesso)
**User Story:** US02  
**Funcionalidade:** Visualização (RF002)  
**Cenário:** Clareza de status

**Dado que** existem tarefas pendentes e concluídas  
**Quando** o usuário visualiza a lista de tarefas  
**Então** a interface deve refletir claramente o status de cada tarefa  
**E** deve existir distinção entre pendentes e concluídas (seções, tags ou filtros)

**Resultado esperado:**
- Identificação clara do status
- Sem ambiguidades entre listas/seções

---

### Caso de Teste 09 — Desmarcar tarefa concluída (retornar para pendente) (sucesso)
**User Story:** US02  
**Funcionalidade:** Retorno de tarefa (RF002)  
**Cenário:** Reabrir tarefa

**Dado que** existe uma tarefa concluída  
**Quando** o usuário desmarca a tarefa (retorna status)  
**Então** o status deve voltar para **“pendente”**  
**E** a tarefa deve retornar para a lista de tarefas pendentes

**Resultado esperado:**
- Status alterado para pendente
- Movimentação correta entre listas

---

### Caso de Teste 10 — Atualização automática das listas ao alterar status (sucesso)
**User Story:** US02  
**Funcionalidade:** Sincronia de listagem (RF002)  
**Cenário:** Atualização imediata

**Dado que** o usuário altera o status de uma tarefa (pendente ↔ concluída)  
**Então** as listas/seções devem ser atualizadas automaticamente  
**E** não deve existir tarefa duplicada (em duas listas ao mesmo tempo)

**Resultado esperado:**
- Sincronia correta
- Sem inconsistências de exibição

---

## 7. Critérios de Aceitação (Consolidados)
- **Criação de tarefa:** deve funcionar em 100% dos casos com dados válidos (título preenchido).
- **Validação de título:** criação deve ser bloqueada quando o título estiver vazio.
- **Conclusão:** tarefa concluída deve ser movida para lista de concluídas.
- **Retorno:** tarefa concluída deve poder voltar para pendente.
- **Registro de conclusão:** data e hora devem ser registradas automaticamente ao concluir.
- **Exibição:** status deve ser claramente identificado pelo usuário.

---

## 8. Procedimento de Teste (Execução Manual Sugerida)
1. Acessar o sistema de gerenciamento de tarefas.
2. Executar os casos de teste 01 a 05 (criação e validações).
3. Criar pelo menos 1 tarefa pendente para executar os testes 06 a 10.
4. Executar os casos de teste 06 a 10 (conclusão e retorno).
5. Registrar os resultados (Passou/Falhou) e observações por caso.

---

## 9. Observações
- Este documento tem finalidade acadêmica e está voltado para a disciplina de **Qualidade de Software**.
- Os cenários foram escritos para serem **claros e rastreáveis**, podendo ser automatizados futuramente via Cucumber (opcional).
