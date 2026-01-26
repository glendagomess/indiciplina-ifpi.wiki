# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.
![Cópia de diagrama drawio](https://github.com/user-attachments/assets/88725010-4aef-417d-80f4-a8fcbbf16e5e)


# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

| Classe | Descrição | Atributos Principais |
|------|---------|--------------------|
| Pessoa | Superclasse que representa qualquer pessoa que interage com o sistema. | nome, email, numero |
| Aluno | Representa o aluno que pode receber advertências e consultar seu histórico. | matricula |
| Responsavel | Representa o responsável legal pelo aluno, que recebe notificações e consulta advertências. | — |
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
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||