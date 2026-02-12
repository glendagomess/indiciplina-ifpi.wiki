# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

<img width="738" height="706" alt="Captura de tela 2026-02-12 000907" src="https://github.com/user-attachments/assets/26fc99f5-9707-4a48-8ef3-540aa7787704" />



# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

| Classe | Descrição | Atributos Principais |
|------|---------|--------------------|
| Pessoa | Superclasse que representa qualquer pessoa que interage com o sistema. | nome, email, numero |
| Aluno | Representa o aluno que pode receber advertências e consultar seu histórico. | matricula |
| Responsavel | Representa o responsável legal pelo aluno, que recebe notificações e consulta advertências. | id, nome, telefone |
| Servidor | Representa o servidor responsável por registrar advertências e penalidades. | matriculaServidor, cargo |
| Cargo | Define o cargo do servidor.| nome |
| Coordenação | Responsável por avisar os responsáveis sobre advertências. | — |
| DiretoriaEnsino | Responsável por receber advertências e gerar relatórios. | — |
| Advertencia | Representa uma advertência aplicada a um aluno. | data, tipo, descricao |
| Penalidade | Representa a penalidade aplicada a partir de uma advertência. | descricao, data, tipo |
| Historico | Armazena o histórico de advertências de um aluno. | advertencias |
| Curso | Representa o curso ao qual o aluno está vinculado. | nome, coordenador |
| Relatorio | Representa um relatório de advertência gerado pelo sistema. | idAluno, tipoAdvertencia, descricao, data |
| Sistema | Responsável por validar advertências e salvar relatórios. | — |

# 4. Dicionário de Dados
### Classe: Pessoa

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| nome | String(100) | Nome completo da pessoa. | Obrigatório |
| email | String(100) | Email para contato e notificações. | Obrigatório, Único |
| numero | Integer | Número de telefone da pessoa. | Obrigatório |

---

### Classe: Responsavel

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| id | Integer  | Identificador do responsavel | Obrigatório |
| nome | String(100) | Nome do responsavel. | Obrigatório |
| numero | Integer | Número de telefone da pessoa. | Obrigatório |

---
### Classe: Aluno

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| matricula | String(50) | Matrícula do aluno no sistema. | Obrigatório, Único |

---

### Classe: Servidor

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| matriculaServidor | String(50) | Identificação única do servidor. | Obrigatório, Único |
| cargo | Cargo | Cargo ocupado pelo servidor. | Obrigatório |

---

### Classe: Cargo

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| nome | String(50) | Nome do cargo do servidor. | Obrigatório |

---

### Classe: Advertencia

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| data | Date | Data de registro da advertência. | Obrigatório |
| tipo | tipoPenalidade | Tipo de penalidade associada. | Obrigatório |
| descricao | String(255) | Descrição da advertência. | Obrigatório |

---

### Classe: Penalidade

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| descricao | String(255) | Descrição da penalidade aplicada. | Obrigatório |
| data | Date | Data da aplicação da penalidade. | Obrigatório |
| tipo | tipoPenalidade | Tipo da penalidade. | Obrigatório |

---

### Classe: Historico

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| advertencias | List\<Advertencia> | Lista de advertências do aluno. | Múltiplos registros |

---

### Classe: Curso

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| nome | String(100) | Nome do curso. | Obrigatório |
| coordenador | String(100) | Nome do coordenador do curso. | Obrigatório |

---

### Classe: Relatorio

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|----|---------|-----------------|
| idAluno | Integer | Identificador do aluno relacionado. | Obrigatório |
| tipoAdvertencia | String(50) | Tipo da advertência registrada. | Obrigatório |
| descricao | String(255) | Descrição detalhada da advertência. | Obrigatório |
| data | Date | Data do registro. | Obrigatório |
