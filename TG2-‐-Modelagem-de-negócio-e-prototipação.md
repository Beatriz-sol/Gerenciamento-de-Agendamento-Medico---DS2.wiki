## 1-) Modelagem de domínio

<img width="1231" height="970" alt="ModeloDeDomínio drawio" src="https://github.com/user-attachments/assets/dc13e154-25cf-42be-ab4e-472c44abf128" />


## 2-) Formato escolhido da modelagem
 
O formato que escolhemos abordar foi o padrão de carrinho de compras.

## 3-) Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.

A modelagem do sistema de agendamento médico foi realizada de forma orientada a objetos, combinando padrões de análise com informações extraídas dos casos de uso. Inicialmente, foram identificadas as entidades principais do sistema, como Paciente, Médico, Atendente, Consulta, Plano de Saúde e Instituições (Hospitais, Clínicas e Consultórios), garantindo que todos os protagonistas do sistema fossem representados de forma adequada. Para evitar redundância e facilitar futuras alterações, foi criada a superclasse Pessoa, reunindo atributos comuns de Paciente, Médico e Atendente, enquanto as subclasses receberam responsabilidades específicas definidas a partir dos casos de uso: o Paciente agenda, cancela e visualiza histórico de consultas; o Atendente gerencia agendas e valida planos de saúde; o Médico consulta horários, registra observações e acessa históricos dos pacientes.

A classe Consulta foi definida como elemento central do sistema, associando-se a Paciente, Médico e Atendente. Os lembretes automáticos foram modelados como composição, garantindo que sua existência depende da consulta, enquanto a relação entre Cliente e Instituições foi representada como agregação, já que hospitais, clínicas e consultórios existem independentemente do sistema. As multiplicidades e navegabilidades foram determinadas com base nas interações descritas nos casos de uso, por exemplo: cada paciente pode ter várias consultas, cada consulta está vinculada a um único paciente e médico, e as consultas conhecem os atores envolvidos para assegurar rastreabilidade e integridade.

Os casos de uso foram essenciais para orientar a modelagem, ajudando a definir responsabilidades, relacionamentos, multiplicidades e dependências de forma alinhada com os processos de agendamento, cancelamento e remarcação de consultas. Durante a modelagem, algumas alterações importantes foram feitas, como a criação da superclasse Pessoa e a inclusão da classe Plano de Saúde para validar a cobertura dos pacientes, garantindo que os requisitos do sistema fossem atendidos. Com isso, o modelo de domínio ficou consistente, completo e pronto para servir de base para a implementação do sistema

## 4-) Prototipação das telas

https://www.figma.com/design/EKW4iXHdzaJxKKTXW1c7u5/Untitled?node-id=0-1&p=f&t=aWA4E0BYTQqR52dM-0

**Tela de login:** Tem como objetivo permitir o acesso dos diferentes perfis de usuários do sistema: Paciente, Hospital e Agendamento. Para acessar o perfil desejado, na parte superior o usuário seleciona o perfil desejado, em seguida ele solicita os dados de acordo, após informações inseridas, o botão "Entrar" valida os dados, dando acesso a outras telas de acordo com o perfil selecionado.

<img width="198" height="441" alt="image" src="https://github.com/user-attachments/assets/4122f600-dc77-403d-a0e3-a3f153fea08f" />

----------------------------------------------------------------------------------------

**Interface principal para o paciente:** Essa tela será a interface principal para o paciente, funcionando como um painel simples e intuitivo, trazendo informações de forma rápida e visual.

**Funcionalidades:**
* Botão "Marque sua consulta": permite que o paciente agende diretamente uma nova consulta com seu médico.
* Próxima Consulta: destaca a data do próximo compromisso médico já agendado.
* Medicamentos: indica a quantidade de medicamentos que o paciente precisa acompanhar ou tomar.
* Exames: mostra o número de exames que o paciente tem pendentes ou já registrados no sistema.
* Saúde : traz um status geral da saúde do paciente, baseada em registros médicos já apresentados.

Já na lateral esquerda, apresentam ícones que acessam outras funcionalidades de acordo com acesso permitido. Permitindo voltar a página inicial e históricos de exames para pacientes, tendo como o botão de documentos o encaminhamento para área de planos de saúde.

<img width="240" height="517" alt="Captura de tela 2025-09-14 020707" src="https://github.com/user-attachments/assets/c84de49e-2f7f-44ad-bcf6-7867c6c3471b" />

-------------------------------------------------------------------------------

**Interface principal do médico:** Essa é a tela principal do médico, funcionando como um painel de gestão hospitalar e acompanhamento de pacientes. 

**Funcionalidades:**

* Taxa de ocupação: mostra a porcentagem de leitos ocupados no hospital ou clínica.
* Emergência: indica a quantidade de casos de emergência em andamento, destacando situações críticas que precisam de atenção imediata.
* Fila de agendamento: botão para acessar a lista de pacientes aguardando consultas ou procedimentos, já encaminhada do agendamento, apenas aguardando a aprovação do médico.
* Pacientes hoje: apresenta o número total de pacientes atendidos no dia de acordo com a especialidade so médico, com a comparação percentual em relação ao dia anterior.

Já na barra lateral esquerda, os ícones são semelhantes aos da tela do paciente,porém tem permissões a diferentes páginas, como lista e informações do paciente, exames solicitados, medicamentos e prescrições.

<img width="244" height="532" alt="image" src="https://github.com/user-attachments/assets/236ab228-37eb-47a4-b84e-342f37017850" />

-------------------------------------------------------------------------------------------------------------------

**Interface principal do agendamento:** Essa tela será ultilizada pelos funcionários rensposáveis pelo agendamento e encaminhamento médico, funcionando como um painel de controle, organizando os pedidos encaminhados dos pacientes.

**Funcionalidades:**

**Resumo do dia (botões superiores):**
 * Total hoje: número total de agendamentos registrados.
 * Confirmados: consultas já aprovadas e validadas.
 * Pendentes: agendamentos aguardando confirmação do médico.
 * Cancelados: consultas desmarcadas, seja pelo paciente ou pela equipe.
 * Concluídos: atendimentos já realizados e finalizados no sistema.

**Agendamentos de hoje (lista central):**
 * Cards com pacientes: Exibe todos os pacientes com agendamentos do dia, informando status, médico rensposável e ações rápidas (como: editar ou cancelar agendamento).
 * Botões de controle: Exibe a possibilidade de inserir um novo paciente na agenda e o filtrar que organiza os agendamentos por status, médico ou horário.

**Lista de espera:**
 * Área para visualizar pacientes que solicitaram consulta, mas ainda não foram encaixados em um horário específico.

Já na barra lateral esquerda, os ícones são semelhantes à outras telas,porém com permissões diferentes, permitindo os funcionários visualizarem agendas médicas, acessar informações básicas de pacientes e encaminhar solicitações para aprovações médicas.

<img width="250" height="542" alt="image" src="https://github.com/user-attachments/assets/a3c36572-e069-4413-9966-a43a2ca170fd" />

--------------------------------------------------------------------------------------------------------------------------------

**Interface principal plano de saúde:** Essa tela é utilizada para o gerenciamento de autorizações de procedimentos junto aos planos de saúde, encaminhado através do agendamento e pacientess.

**Funcionalidades:**

**Resumo do dia (botões superiores):**

* Total hoje: número total de solicitações de autorização recebidas.
* Aprovados: pedidos já liberados pelo plano de saúde.
* Pendentes: solicitações em análise, aguardando resposta.
* Rejeitados: pedidos negados pelo plano.
* Tempo médio: tempo médio de resposta das autorizações no dia, exibido em horas.

**Barra central:**
* É exibido um botão de navegabilidade entre diferentes páginas.

**Autorizações Pendentes (lista central):**

* Ferramentas de busca e filtro 
* Apresenta os pacientes que aguardam liberação.
* Nome do paciente e número da solicitação (ID)
* Botões de ação rápida: é exibido o botão confirmar (para aprovação), rejeitar (para negar solicitação) e dados do paciente (para informações mais de talhadas).

<img width="248" height="546" alt="image" src="https://github.com/user-attachments/assets/b01c9d13-19e9-40af-904f-9164012dbb09" />





