# Documento de Requisitos

## Requisitos Funcionais

**Prioridades**: Essencial, Importante e Desejável.

### Cadastrar Instituição

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar a instituição à qual o núcleo pertence

Incluindo:

- *CNPJ
- Nome
- Campus
- Logo
- Endereço
- Telefone
- Site

### Cadastrar Núcleo

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar o Núcleo

Incluindo:

- *Código
- Nome
- Descrição
- Coordenador(Professor)

### Cadastrar Prédio

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar os prédios que fazem partes da instituição

Incluindo:

- *Código
- Nome
- Número de salas
- Número de banheiros
- Elevador
- Acessibilidade

### Cadastrar Salas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar as salas que compõem o núcleo

Incluindo:

- *Codigo
- Quantidade de lugares na sala
- Tipo
- Prédio

### Cadastrar Tipos de Salas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar os tipos de salas existentes na instituição

Incluindo:

- Código
- Descrição

### Cadastrar Curso

Prioridade: Essencial

O sistema deve permitir que o administrador cadastre os cursos que utilizam as dependencias do núcleo

Incluindo:

- *Codigo
- Nome
- Nível

### Cadastrar Disciplinas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar disciplinas que serão lecionadas no núcleo

Incluindo:

- *Codigo
- Nome
- Quantidade de créditos
- Curso
- Tipo de sala requerida

### Cadastrar Professores

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar os
professores do núcleo incluindo:

- Nome
- Último Nome
- Titularidade
- *SIAPE
- Email
- Status

### Cadastrar Turmas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar uma turma vinculando a mesma com sua respectiva disciplina e professor responsável

Incluindo:

- *Codigo
- Semestre
- Professor
- Horário
- Sala
- Disciplina

### Cadastrar Eventos

Prioridade: Essencial

O sistema deve permitir o administrador cadastrar um evento que será realizado nas depêndencias do núcleo

Incluindo:

- *Codigo
- Data
- Título do evento
- Sala requisitada
- Horário
- Professor Responsável

### Cadastrar Aluno Bolsista

Prioridade: Essencial

O sistema deve permitir que os professores cadastrem alunos que participam de alguma atividade desenvolvida no nuclo

Incluindo:

- Matricula
- Nome
- Curso
- Atividade

### Cadastrar Atividades

Prioridade: Essencial

O sistema deve permitir que os professores cadastrem as atividades de ensino, pesquisa e extensão desenvolvidas no núcleo

Incluindo:

- Título da atividade
- Tipo
- Área
- Professor orientador
- Aluno(s) responsável(eis)

### Cadastrar Estrutura de Horário

Prioridade: Essencial

O sistema deve permitir ao administrador criar e alterar a extrutura de divisão de horários da instituição, incluindo os intervalos em que as salas ficam fechadas

Incluindo:

- Horário de início e término de aulas
- Horário de início e término de intervalos

### Cadastrar Horario do Professor

Prioridade: Desejável

O sistema deve permitir que o professor cadastre seus horários disponiveis para lecionar e dar atendimento a fim de que seja montada a agenda semanal

### Cadastrar Horário do Núcleo

Prioridade: Desejável

O sistema deve permitir que o administrador crie e altere a agenda semanal do núcleo a partir das turmas e horários dos professores

Incluindo:

- Ano
- Semestre
- Turma
- Horário dos professores

### Cadastrar Avisos

Prioridade: Desejável

O sistema deve permitir que os usuários adicionem avisos como convites para casamentos e eventos externos ao núcleo que ficarão disponíveis para o público em geral. Avisos de aniversários são gerados automáticamente pelo sistema e exibidos no quadro

Incluíndo:

- Data
- Título do aviso
- Conteúdo do aviso
- Anexo(s)

### Cadastrar Propostas

Prioridade: Desejável

O sistema deve permitir aos professores submeterem propostas para serem avaliadas pelo administrador e gerado o seu relatório (RF009)

Incluindo:

- *Codigo
- Professor
- Título da proposta
- Descrição
- Motivação

### Cadastrar Requisições de Manutenção

Prioridade: Desejável

O sistema deve permitir que os professores façam requisições para manutenção de equipamentos e salas no núcleo para o administrador tomar as devidas providências

Incluindo:

- *Codigo
- Motivo
- Prédio
- Sala
- Descrição
- Data
- Grau de prioridade

### Cadastrar Reuniões

Prioridade: Desejável

O sistema deve permitir que o administrador cadastre reuniões com os professores do núcleo

Incluindo:

- *Código
- Data
- Pauta
- Ata
- Professores
- Núcleo

### Gerar Relatorios

Prioridade: Importante

O sistema deve permitir ao administrador a geração dos seguintes relatórios:

- Horários do departamento
- Status dos Professores
- Eventos

### Bloquear Ocupação de Salas

Prioridade: Essencial

O sistema deve bloquear o administrador de associar alguma sala a uma turma ou evento se já existir algo no horario pretendido

### Emitir Notificações

Prioridade: Desejável

O sistema deve emitir notificações pertinentes àos usuários

Incluindo:

- Ocupação de alguma sala de aula por um evento que coincida com aula
- Reunião marcada no núcleo

## Requisitos Não Funcionais

### Autenticação

Prioridade: Essencial

O sistema deve fornecer meios para autenticação segura dos usuarios

### Restringir Operações

Prioridade: Essencial

O sistema deve distinguir entre diferentes níveis de permissões para o uso do sistema, dependendo da função do usuário

### 3. [NF003] Registro de Atividades

Prioridade: Essencial

O sistema deve armazenar os registros das atividades de cada usuários para fins de consulta