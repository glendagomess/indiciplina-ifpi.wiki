# 1. Escopo do Projeto
O projeto tem como escopo propor melhorias no SUAP para tornar o processo disciplinar mais rápido e eficiente. As mudanças incluem permitir que professores registrem advertências, criar um fluxo simples de validação pelo coordenador e enviar notificações automáticas aos responsáveis. O objetivo é reduzir atrasos, eliminar o uso de papel e garantir que pais, professores e coordenação recebam informações.
# 2. Problema
## 2.1 Instrução do Problema

| Item | Descrição |
|------|-----------|
| **O problema é** | O processo disciplinar é lento, porque apenas o coordenador pode registrar advertências no SUAP, causando atrasos. |
| **O que afeta / quem afeta** | Afeta professores (sem autonomia para registrar), coordenadores (sobrecarregados), pais (informados tarde), e alunos (podem ser suspensos sem aviso prévio aos responsáveis). |
| **O impacto do problema é** | Comunicação tardia, acúmulo de papel e perda de controle sobre as advertências. |
| **Uma solução seria** | Melhorar o próprio SUAP, permitindo que professores registrem advertências, criando fluxo de validação para o coordenador e implementando envio automático de notificações aos pais dentro do sistema, eliminando papel e agilizando o processo. |

## 2.2 Problemas a Serem Resolvidos
| Problema | Descrição |
|----------|-----------|
| Registro lento de advertências | Apenas o coordenador pode registrar no SUAP, causando atrasos de dias ou semanas. |
| Falta de autonomia para professores | Professores não conseguem registrar ocorrências imediatamente no momento em que acontecem. |
| Comunicação tardia com os pais | Notificações chegam muito tarde, fazendo com que os responsáveis não saibam das advertências anteriores. |
| Risco de suspensão sem aviso | Alunos podem atingir duas advertências e serem suspensos sem que os pais tenham sido informados previamente. |
| Excesso de papel | Advertências precisam ser impressas, assinadas e entregues manualmente, atrasando o processo. |
| Sobrecarga do coordenador | Todas as ocorrências dependem do coordenador, aumentando o acúmulo de tarefas e atrasando registros. |
| Falta de controle visual das advertências | O sistema não alerta automaticamente quando o aluno está próximo de suspensão. |
| Ata de reuniões manual | Reuniões precisam ser transcritas manualmente, consumindo tempo e gerando inconsistências. |

# 3. Descrição da Parte Interessada e do Usuário
| Parte Interessada / Usuário | Descrição |
|-----------------------------|-----------|
| **Coordenador do Curso** | Responsável por validar as advertências no SUAP. É sobrecarregado pelo processo atual e precisa de um fluxo mais rápido e simples para aprovar registros feitos pelos professores. |
| **Professores** | São quem presencia a indisciplina, mas não podem registrar diretamente no SUAP. Necessitam de autonomia para registrar advertências imediatamente. |
| **Pais ou Responsáveis** | Precisam ser informados rapidamente sobre o comportamento do aluno. Recebem avisos atrasados, o que prejudica o acompanhamento. |
| **Alunos** | A comunicação atrasada pode gerar injustiças, como suspensão sem aviso prévio aos responsáveis. |
| **Instituição de Ensino** | A escola depende de um processo disciplinar eficiente. Os atrasos atuais geram acúmulo de papel, falhas administrativas e falta de controle. |
# 4. Visão Geral do Produto
## 4.1 Perspectiva do Produto
Aprimorando o módulo disciplinar já existente. O objetivo não é substituir o sistema, mas adaptar, expandir e otimizar suas funcionalidades para resolver problemas de atraso, comunicação e excesso de burocracia.
Essas melhorias permitirão que professores registrem advertências no momento da ocorrência, enquanto o coordenador assume apenas o papel de validar. O sistema passará a oferecer notificações automáticas aos pais e um acompanhamento mais claro da situação disciplinar do aluno.
## 4.2 Resumo dos Recursos
1. Registro de advertências pelos professores: Permite que ocorrências sejam registradas de forma imediata no SUAP.
2. Validação rápida do coordenador: Coordenador aprova ou rejeita advertências sem precisar inseri-las manualmente.
3. Notificações instantâneas aos pais: Envio automático de avisos por e-mail ou aplicativo, substituindo o papel.
4. Controle automático das advertências: Sistema avisa quando o aluno está próximo de suspensão (1ª, 2ª e 3ª advertência).
5. Diminuição do uso de papel: Advertências e comunicados passam a ser digitais.
6. Auxílio na criação de atas de reunião: Geração de atas com base em registros ou transcrição automática.


# 5. Recursos do Produto(Funcionalidades)
| Recurso | Descrição |
|--------|-----------|
| **Registro de advertência pelos professores** | Permite que professores registrem ocorrências diretamente no SUAP, ficando pendente apenas a validação do coordenador. |
| **Fila de validação para coordenadores** | Centraliza todas as advertências registradas pelos professores, facilitando a visualização e aprovação rápida. |
| **Notificação automática aos responsáveis** | Após a validação, o SUAP envia automaticamente um aviso por e-mail aos pais ou responsáveis. |
| **Aviso de risco de suspensão** | O sistema alerta pais e coordenadores quando o aluno está próximo de atingir o limite de advertências que leva à suspensão. |
| **Geração automática de ata de reunião** | O SUAP gera automaticamente um documento padrão com o histórico de advertências e datas, facilitando reuniões com pais. |
# 6. Caso de Uso
## 6.1 Diagrama de Caso de Uso
<img width="661" height="705" alt="Captura de tela 2026-02-12 130107" src="https://github.com/user-attachments/assets/95bb41a4-c8a2-4be2-b971-1fd20590e4a0" />


## 6.2 Fluxo de Caso de Uso
Fluxo Principal

1. O professor acessa o sistema.
2. Seleciona “Registrar Ocorrência”.
3. Preenche as informações: aluno, tipo de indisciplina, descrição.
4. Envia o registro.
5. O sistema salva a ocorrência.
6. O sistema envia automaticamente notificação aos pais.
7. O sistema verifica o histórico do aluno. Se o número de ocorrências ultrapassa o limite, o sistema: envia aviso de “risco de suspensão” ao coordenador.

# 7. Restrições
## 7.1 Restrições de Design
1. As funcionalidades devem ser integradas ao ambiente já existente do SUAP, sem alterar sua estrutura principal.  
2. A interface deve seguir o padrão visual e de navegação do SUAP, mantendo consistência com o sistema atual.  
3. Todas as ações (registro, validação, notificações) devem respeitar os perfis e permissões já definidos no SUAP.  
4. O design deve ser simples para não aumentar a curva de aprendizado de professores e coordenadores.  

## 7.2 Restrições de Segurança
1. Apenas usuários autenticados no SUAP podem acessar ou registrar advertências.  
2. Professores só podem registrar advertências; modificação e validação continuam restritas ao coordenador.  
3. Pais e responsáveis só podem visualizar advertências referentes aos seus filhos.  
4. A comunicação de dados (incluindo notificações) deve ser criptografada.  

## 7.3 Restrições de Metodologia (Processos e Ferramentas)
1. As melhorias propostas devem utilizar apenas processos e ferramentas já compatíveis com o SUAP.
2. A solução deve seguir as metodologias já usadas pelo IFPI, como o fluxo atual de registro e validação de advertências.
3. Qualquer automatização deve respeitar as permissões já existentes no sistema (professor registra, coordenador valida).
4. Só podem ser sugeridas tecnologias que o SUAP suporte, como notificações internas, API própria ou módulos adicionais.
5. O desenvolvimento de novas funções deve manter padrão semelhante ao código e estrutura existentes no SUAP.

