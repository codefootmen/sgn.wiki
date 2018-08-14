# Documento de Requisitos

## Requisitos Funcionais

**Prioridades**: Essencial, Importante e Desejável.

### Cadastro de Professores

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar os
professores do núcleo incluindo:

- Nome
- Último Nome
- Titularidade
- *SIAPE
- Email
- Status

### Cadastro de Disciplinas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar disciplinas que serão lecionadas no núcleo

Incluindo:

- *Codigo
- Nome
- Quantidade de créditos
- Curso

### Cadastro de Turmas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar uma turma vinculando a mesma com sua respectiva disciplina e professor responsável

Incluindo:

- *Codigo
- Semestre
- Professor
- Horário
- Disciplina

### Cadastro de Salas

Prioridade: Essencial

O sistema deve permitir ao administrador cadastrar as salas que compõem o núcleo

Incluindo:

- *Codigo
- Quantidade de lugares na sala
- Tipo

### Cadastro de Eventos

Prioridade: Essencial

O sistema deve permitir o administrador cadastrar um evento que será realizado nas depêndencias do núcleo

Incluindo:

- *Codigo
- Data
- Título do evento
- Sala requisitada
- Horário
- Responsável

### Cadastro de Curso

Prioridade: Essencial

O sistema deve permitir que o administrador cadastre os cursos que utilizam as dependencias do núcleo

Incluindo:

- *Codigo
- Nome
- Nível

### Horario do Professor

Prioridade: Desejável

O sistema deve permitir que o professor cadastre seus horários disponiveis para lecionar e dar atendimento a fim de que seja montada a agenda semanal

### Ocupação de Salas

Prioridade: Essencial

O sistema deve bloquear o administrador de associar alguma sala a uma turma ou evento se já existir algo no horario pretendido

### Geração de Relatorios

Prioridade: Importante

O sistema deve permitir ao administrador a geração dos seguintes relatórios:

- Horários do departamento
- Status dos Professores
- Eventos

### Horário do Núcleo

Prioridade: Desejável

O sistema deve permitir que o administrador crie e altere a agenda semanal do núcleo a partir das turmas e horários dos professores

Incluindo:

- Turma
- Horário dos professores

### Envio de Notificações

Prioridade: Desejável

O sistema deve permitir que o administrador envie notificações para os professores selecionados

Incluindo:

- Professores
- Assunto
- Conteúdo
- Data

### Quadro de Avisos

Prioridade: Desejável

O sistema deve permitir que os usuários adicionem avisos como convites para casamentos e eventos externos ao núcleo que ficarão disponíveis para o público em geral. Avisos de aniversários são gerados automáticamente pelo sistema e exibidos no quadro

Incluíndo:

- Data
- Título do aviso
- Conteúdo do aviso
- Anexo(s)

### Requisições de Manutenção

Prioridade: Desejável

O sistema deve permitir que os professores façam requisições para manutenção de equipamentos e salas no núcleo para o administrador tomar as devidas providências

Incluindo:

- *Codigo
- Motivo
- Sala
- Descrição

### Importação de Dados

Prioridade: Desejável

O sistema deve permitir que os usuários importem seus dados de outros bancos como SIGA e SIGAA seguindo alguma formato amplamente usado, como CSV ou JSON

### Exportação de Dados

Prioridade: Desejável

O sistema deve permitir que o administrador exporte as bases de dados cadastradas

### Cadastrar atividades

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

### Personalizações

Prioridade: Desejável

O sistema deve permitir ao administrador configurar a forma que serão apresentados os relatórios e horários, podendo alterar logos, rodapés e cabeçalhos

### Propostas

Prioridade: Desejável

O sistema deve permitir aos professores submeterem propostas para serem avaliadas pelo administrador e gerado o seu relatório (RF009)

Incluindo:

- *Codigo
- Professor
- Título da proposta
- Descrição
- Motivação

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