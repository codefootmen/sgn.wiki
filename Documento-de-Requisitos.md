# Documento de Requisitos

## Requisitos Funcionais

**Prioridades**: Essencial, Importante e Desejável.

### 1. [RF001] Cadastro de Professores

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar os
professores do núcleo incluindo:

- Nome
- Último Nome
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
- Curso

### 3. [RF003] Cadastro de Turmas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar uma turma vinculando a mesma com sua respectiva disciplina e professor responsável

Incluindo:

- Semestre
- Professor
- Horário
- Disciplina
- Codigo

### 4. [RF004] Cadastro de Salas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar as salas que compõem o núcleo

Incluindo:

- Código da sala
- Quantidade de lugares na sala
- Tipo

### 5. [RF005] Cadastro de Eventos

Prioridade: Essencial

O sistema deve permitir o administrador cadastrar um evento que será realizado nas depêndencias do núcleo

Incluindo:

- Data
- Título do evento
- Sala requisitada
- Horário
- Responsável

### 6. [RF006] Cadastro de Curso

Prioridade: Essencial

O sistema deve permitir que o administrador cadastre os cursos que utilizam as dependencias do núcleo

Incluindo:

- Nome
- Nível

### 7. [RF007] Horario do Professor

Prioridade: Desejável

O sistema deve permitir que o professor cadastre seus horários disponiveis para lecionar e dar atendimento a fim de que seja montada a agenda semanal

### 8. [RF008] Ocupação de Salas

Prioridade: Essencial

O sistema deve bloquear o administrador de associar alguma sala a uma turma ou evento se já existir algo no horario pretendido

### 9. [RF009] Geração de Relatorios

Prioridade: Importante

O sistema deve permitir ao administrador a geração dos seguintes relatórios:

- Horários do departamento
- Status dos Professores
- Eventos

### 10. [RF010] Horário do Núcleo

Prioridade: Desejável

O sistema deve permitir que o administrador crie e altere a agenda semanal do núcleo a partir das turmas e horários dos professores

Incluindo:

- Turma
- Horário dos professores

### 11. [RF011] Envio de Notificações

Prioridade: Desejável

O sistema deve permitir que o administrador envie notificações para os professores selecionados

Incluindo:

- Professores
- Assunto
- Conteúdo
- Data

### 12. [RF012] Quadro de Avisos

Prioridade: Desejável

O sistema deve permitir que os usuários adicionem avisos como convites para casamentos e eventos externos ao núcleo que ficarão disponíveis para o público em geral. Avisos de aniversários são gerados automáticamente pelo sistema e exibidos no quadro

Incluíndo:

- Data
- Título do aviso
- Conteúdo do aviso
- Anexo(s)

### 13. [RF013] Requisições de Manutenção

Prioridade: Desejável

O sistema deve permitir que os professores façam requisições para manutenção de equipamentos e salas no núcleo para o administrador tomar as devidas providências

Incluindo:

- Motivo
- Sala
- Descrição

### 14. [RF014] Importação de Dados

Prioridade: Desejável

O sistema deve permitir que os usuários importem seus dados de outros bancos como SIGA e SIGAA seguindo alguma formato amplamente usado, como CSV ou JSON

### 15. [RF015] Exportação de Dados

Prioridade: Desejável

O sistema deve permitir que o administrador exporte as bases de dados cadastradas

### 16. [RF016] Cadastrar atividades

Prioridade: Essencial

O sistema deve permitir que os professores cadastrem as atividades de ensino, pesquisa e extensão desenvolvidas no núcleo

Incluindo:

- Título da atividade
- Tipo
- Área
- Professor orientador
- Aluno(s) responsável(eis)

### 17. [RF017] Cadastrar Estrutura de Horário

Prioridade: Essencial

O sistema deve permitir ao administrador criar e alterar a extrutura de divisão de horários da instituição, incluindo os intervalos em que as salas ficam fechadas

Incluindo:

- Horário de início e término de aulas
- Horário de início e término de intervalos

### 18. [RF018] Personalizações

Prioridade: Desejável

O sistema deve permitir ao administrador configurar a forma que serão apresentados os relatórios e horários, podendo alterar logos, rodapés e cabeçalhos

### 19. [RF019] Propostas

Prioridade: Desejável

O sistema deve permitir aos professores submeterem propostas para serem avaliadas pelo administrador e gerado o seu relatório (RF009)

Incluindo:

- Professor
- Título da proposta
- Descrição
- Motivação

### 20. [RF020] Cadastrar Instituição

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar a instituição à qual o núcleo pertence

Incluindo:

- Nome
- Campus
- Logo
- Endereço
- Telefone
- Site

## Requisitos Não Funcionais

### 1. [NF001] Autenticação

Prioridade: Essencial

O sistema deve fornecer meios para autenticação segura dos usuarios

### 2. [NF002] Restringir Operações

Prioridade: Essencial

O sistema deve distinguir entre diferentes níveis de permissões para o uso do sistema, dependendo da função do usuário

### 3. [NF003] Registro de Atividades

Prioridade: Essencial

O sistema deve armazenar os registros das atividades de cada usuários para fins de consulta