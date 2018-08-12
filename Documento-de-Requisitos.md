# Documento de Requisitos

## Requisitos Funcionais

**Prioridades**: Essencial, Importante e Desejável.

### 1. [RF001] Cadastro de Professores

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar os
professores do núcleo incluindo:

- Nome
- Ultimo Nome
- Titularidade
- SIAPE
- Email
- Status

### 2. [RF002] Cadastro de Disciplinas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar disciplinas que serão lecionadas no núcleo

Incluindo:

- Nome
- Quantidade de créditos

### 3. [RF003] Cadastro de Turmas

Prioridade: Essencial
O sistema deve permitir ao administrador cadastrar uma turma vinculando a mesma com sua respectiva disciplina e professor responsável
incluindo:

- Semestre
- Professor
- Horário
- Disciplina

### 4. [RF004] Cadastro de Salas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar salas, incluindo:

- Numero da sala
- Numero de lugares na sala
- Tipo

### 5. [RF005] Cadastro de Eventos

Prioridade: Essencial

O sistema deve permitir o administrador cadastrar um evento que será realizado nas depêndencias do núcleo

Incluindo:

- Data
- Titulo do evento
- Sala requisitada
- Horário
- Responsável

### 6. [RF006] Status das Salas

Prioridade: Essencial

Salas devem ter status de disponibilidade para uso em certas datas e horarios

### 7. [RF007] Horario do Professor

Prioridade: Desejável

O sistema deve permitir que o professor cadastre seus horários disponiveis para lecionar e dar atendimento para que seja montada a agenda semanal

Incluindo:

- Email do professor
- SIAPE
- Horário disponível

### 8. [RF008] Ocupação de Salas

Prioridade: Essencial

Salas podem ser ocupadas por turmas ou eventos. Uma vez ocupadas,
não poderão ser utilizadas por mais ninguém

### 9. [RF009] Geração de Relatorios

Prioridade: Importante

O sistema deve permitir ao administrador a geração dos seguintes relatorios:

- Horarios do departamento
- Status dos Professores
- Eventos

### 10. [RF010] Horario do Núcleo

Prioridade: Desejável

O sistema deve permitir que o administrador crie e altere a agenda do semanal do núcleo a partir das turmas e horários dos professores

Incluindo:

- Turma
- Horário dos professores

### 11. [RF011] Envio de Memorandos

Prioridade: Desejável

O sistema deve permitir que o administrador envie memorando para os professores selecionados

Incluindo:

- Professores
- Assunto
- Conteúdo do memorando
- Data

### 12. [RF012] Quadro de Avisos

Prioridade: Desejável

O sistema deve permitir que os usuários adicionem avisos como convites para casamentos e eventos externos ao núcleo que ficaram disponíveis para o público em geral. Avisos de aniversários são gerados automáticamente pelo sistema e exibidos no quadro

Incluíndo:

- Data
- Titulo do aviso
- Conteúdo do aviso
- Anexo(s)

### Requisitos Não Funcionais

### 1. [NF001] Autenticação

Prioridade: Essencial

O sistema deve fornecer meios para autenticação segura dos usuarios

### 2. [NF002] Restringir Operações

Prioridade: Essencial

O sistema deve distinguir entre diferentes níveis de permissões
para o uso do sistema, dependendo da função do usuário
