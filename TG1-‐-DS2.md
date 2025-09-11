# Sistema de gerenciamento de consultas médicas

## 1-) Cenário de negócio / Concepção:

### Problema ou oportunidade percebida:
O processo convencional de agendamento de consultas médicas, realizado principalmente por telefone, apresenta diversas dificuldades: demora no atendimento, falhas na comunicação, desorganização na agenda e um alto índice de pacientes que não comparecem às consultas (gerando prejuízos financeiros e desperdício de horários). Diante disso, surge a oportunidade de desenvolver um sistema digital de gerenciamento de consultas médicas que permita maior autonomia para o paciente, eficiência para os atendentes e organização para os médicos, reduzindo falhas e otimizando o uso da agenda.

### Razão ou justificativa para esta demanda:
O sistema se justifica pela necessidade de facilitar as limitações do agendamento convencional, oferecendo:

* Agilidade: agendamento imediato sem depender de contato telefônico;
* Organização: agenda integrada com médicos e atendentes em tempo real;
* Redução de faltas: envio de lembretes automáticos aos pacientes;
* Transparência: comunicação clara entre sistema, paciente, atendente e médico;
* Praticidade: possibilidade de remarcar ou cancelar consultas de forma simples.

### Descrição do produto de software que será produzido:
Será desenvolvido um sistema para gerenciamento de consultas médicas online. Principais funcionalidades esperadas:

* Cadastro e autenticação de pacientes, médicos e atendentes;
* Agendamento, cancelamento e remarcação de consultas;
* Emissão de lembretes automáticos via e-mail/SMS/notificação/aplicativos de mensagem;
* Visualização de disponibilidade de horários em tempo real;
* Relatórios de atendimentos, consultas realizadas, cancelamentos e faltas;
* Área administrativa para gerenciar especialidades, médicos e horários.

### Clientes e Usuários envolvidos

### Clientes:
 * Hospitais, consultórios médicos e clinicas que contratam o software para assim gerenciar a agenda.
 * Sistema de saúde publico;

### Usuário direto:
* Pacientes:
  * Realizam agendamentos, cancelamentos ou remarcações de consultas.
  * Consultam o histórico de atendimentos.

* Atendentes:
  * Gerenciam as agendas dos médicos e coordenam os horários de consultas.
  * Confirmam, reagendam ou cancelam consultas.

* Médicos:
  * Acessam e gerenciam suas agendas pessoais.
  * Consultam as consultas confirmadas e registram observações sobre os atendimentos.

###  Demais envolvidos;
* Plano de saúde: 
  * Validam a cobertura do paciente para as consultas agendadas.

### Principais critérios de qualidade para o produto:
* Usabilidade: Interface simples, fácil de usar até para usuários sem experiência tecnológica.
* Disponibilidade: Sistema acessível durante 24h, sete dias por semana.
* Segurança: Proteção de dados médicos e pessoais dos pacientes (LGPD).
* Desempenho: Resposta rápida para evitar atrasos.
* Confiabilidade: Garantir que agendamentos não sejam perdidos ou duplicados.
* Escalabilidade: Suporte a clínicas e especialidades conforme o sistema.


==ok, corrigido primeira parte

## 2-) Caso de uso resumido:
------------------------------
### Paciente

* Agendar consulta → Paciente escolhe a especialidade e um horário disponível para marcar a consulta.
* Remarcar consulta → Paciente altera a data ou horário de uma consulta já agendada, escolhendo uma nova opção disponível.
* Cancelar consulta → Paciente cancela a consulta previamente agendada, liberando o horário para outros pacientes.
* Receber notificação de lembrete → Paciente recebe notificações automáticas sobre o status da consulta (lembretes antes da consulta).
* Visualizar histórico de consultas → Paciente acessa o histórico de suas consultas anteriores, incluindo informações sobre médicos, informações sobre a receita médica e tratamentos realizados.

### Atendente

* Gerenciar agenda de médicos → Atendente organiza a agenda de médicos, incluindo, modificando ou removendo horários disponíveis.
* Confirmar ou reagendar consulta → Atendente confirma a consulta ou altera o horário, de acordo com a solicitação do paciente ou médico.
* Cancelar consulta → Atendente pode cancelar uma consulta, alterando a agenda do médico e notificando o paciente.
* Verificar elegibilidade do plano de saúde → Atendente verifica se o paciente tem cobertura do plano de saúde para a consulta agendada.

### Médico

* Acessar Agenda Pessoal → O médico consulta sua agenda de consultas agendadas para visualizar horários disponíveis e ocupados.
* Configurar Horários Livres → O médico define os horários disponíveis para atendimento, ajustando conforme sua disponibilidade.
* Registrar Observações de Consulta → O médico registra informações sobre o atendimento, como diagnóstico ou prescrição.
* Visualizar Histórico de Pacientes → O médico acessa o histórico de consultas do paciente para obter informações sobre tratamentos anteriores.

Plano de Saúde

Validar Consulta para Autorização → O plano de saúde verifica se o paciente tem direito ao atendimento conforme seu plano.

Gerar Relatório para Auditoria → O plano de saúde gera relatórios para auditoria e verificação das consultas realizadas, visando o faturamento.



----------------------------------------

##  Priorização de requisitos

### Funcionalidades essenciais
* Cadastro e login de usuários (pacientes, médicos, atendentes, admin)
* Agenda de consultas com agendamento, reagendamento e cancelamento
* Notificações automáticas por e-mail/SMS/WhatsApp, assim que marcar a consulta e em breves períodos até o dia da consulta
* Histórico de consultas acessível ao paciente e médico
* Conformidade com LGPD 
* Confirmação de presença do paciente
* Médico controla seus horários livres
* Controle de capacidade por horário (evitar overbooking)
* Backup automático de dados críticos
* Validação de dados médicos básicos (alergias, etc.)

### Funcionalidades importantes
* Relatórios para gestores como de ocupação, não comparecimento e estatísticas
* Fila de espera automatizada
* Integração com agendas virtuais (exemplo via google)
* Pagamento online, pagando 50% para agendar (garantindo sua reserva) e o restante após a consulta, via aplicativo
* Sistema de avaliação pós-consulta (feedback dos pacientes)
* Exportação de dados para auditoria/compliance

### Funcionalidade desejaveis 
* Aplicativo mobile para usuários finais (Android/iOS)
* Teleconsulta integrada (chamada de vídeo)
* Reconhecimento de voz para acessibilidade
* Integração com convênios e planos de saúde
* Notificação por push no celular

### Funcionalidades que não serão implementadas
* Prescrição médica digital integrada
* Chat online com médicos
* Integração com farmácias ou laboratórios externos

# Padrões fundamentais de qualidade do produto: 

## Segurança 
A segurança do sistema deve garantir a proteção dos dados pessoais e sensíveis dos pacientes, de acordo com a LGPD. Para isso, as informações serão criptografadas tanto no banco de dados quanto durante a transmissão pela internet. O acesso ocorrerá por autenticação segura, com senhas fortes, autenticação em dois fatores para perfis críticos e controle de acesso por papéis, assegurando que cada usuário visualize apenas dados permitidos de acordo ao seu perfil. Além disso, é essencial manter registros de auditoria das ações realizadas, backups automáticos e medidas de alta disponibilidade, garantindo a confidencialidade, integridade e confiabilidade do sistema.
 
## Usabilidade
O agendamento será oferecido com uma interface simples e intuitiva para qualquer tipo de usuário, no primeiro acesso será oferecido um tutorial especializado para cada tipo de usuário, impedindo qualquer barreira tecnológica.

## Disponibilidade
O sistema estará acessível 24 horas por dia, 7 dias por semana, para atender pacientes e profissionais de saúde a qualquer momento.

## Segurança
A segurança é fundamental para proteger os dados médicos e pessoais dos pacientes, em conformidade com a LGPD.

## Desempenho
O sistema deve ter uma resposta rápida para evitar atrasos no processo de agendamento e nas consultas de dados.

## Confiabilidade
Para garantir que os agendamentos não sejam perdidos ou duplicados, o sistema utilizará um controle de transações que assegura a integridade dos dados.

## Escalabilidade
O sistema será projetado para suportar o crescimento do número de clínicas, especialidades e usuários.

## Objetivos de cada ator:
# Paciente
Objetivo: Agendar, reagendar e cancelar consultas com autonomia e facilidade, a qualquer momento e de qualquer lugar. O paciente quer receber lembretes automáticos para não esquecer a consulta, visualizar seu histórico médico e de agendamentos, e manter seus dados pessoais seguros, em conformidade com a LGPD.

# Atendente
Objetivo: Gerenciar a agenda de consultas de forma eficiente e organizada, otimizar a comunicação com pacientes e médicos, e reduzir o número de faltas. O atendente busca agilidade no processo de agendamento, acesso em tempo real à disponibilidade dos profissionais e a capacidade de gerar relatórios para o gerenciamento da clínica.

# Plano de saúde
Objetivo: Otimizar o processo de autorização e verificação de elegibilidade para as consultas. O plano de saúde busca agilizar a comunicação com a clínica e o paciente, garantir a conformidade nas transações e facilitar o processamento de pagamentos e a auditoria de serviços.

# Médico
Objetivo: Ter controle total sobre sua agenda e horários disponíveis, visualizar o histórico de consultas de seus pacientes e acessar informações essenciais para o atendimento. O médico quer um sistema que facilite a gestão de sua rotina, permitindo focar na consulta sem se preocupar com a logística de agendamentos.

## Casos de Uso Resumidos
### 1- Agendar uma Consulta:
O paciente escolhe um médico e um horário para a consulta.

### 2- Gerenciar Agenda:
O atendente visualiza, reagenda ou cancela consultas e gerencia a disponibilidade dos médicos.

### 3- Verificar Elegibilidade do Plano de Saúde:
 O atendente ou o sistema verifica a elegibilidade do paciente com o plano de saúde para autorizar a consulta.

### 4- Receber Notificação de Consulta:
 O paciente recebe lembretes automáticos sobre seu agendamento.

### 5- Gerar Relatório de Ocupação:
 O atendente gera relatórios sobre a taxa de ocupação dos médicos e o número de faltas.

### 6- Configurar Horários Livres:
 O médico define e ajusta seus horários de atendimento na agenda.

## Fluxos Alternativos e de Exceção
### 1. Caso de Uso: Agendar uma Consulta
- Fluxo Alternativo: Se o paciente tentar agendar um horário que já foi preenchido, o sistema exibirá uma mensagem de erro e sugerirá horários alternativos.
- Exceção: Se houver uma falha de conexão com o banco de dados durante o agendamento, o sistema informará o paciente e solicitará que ele tente novamente.
### 2. Caso de Uso: Gerenciar Agenda
- Fluxo Alternativo: Se o atendente tentar cancelar um agendamento com menos de 24 horas de antecedência, o sistema emitirá um alerta, mas permitirá a ação.
- Exceção: Se o sistema falhar ao salvar as alterações na agenda, uma notificação de erro será exibida para o atendente.
### 3. Caso de Uso: Verificar Elegibilidade do Plano de Saúde
- Fluxo Alternativo: Se a verificação do plano de saúde falhar, o sistema exibirá uma mensagem indicando o erro e permitirá que o atendente tente a verificação novamente.
- Exceção: Se o plano de saúde não autorizar a consulta por falta de cobertura, o sistema notificará o atendente, que poderá informar o paciente sobre as opções de pagamento particular.

## Descrição casos de uso
## Caso de Uso 1: Agendar uma Consulta
Este caso de uso permite que um paciente agende uma consulta de forma autônoma e online.

## Ator Principal: Paciente
## Objetivo: O paciente deseja marcar uma consulta de forma simples e rápida.

## Pré-condições:
 O paciente deve estar cadastrado e logado no sistema.

## Fluxo Principal:
1- O paciente acessa a área de agendamentos.

2- O sistema exibe opções de médicos, especialidades e horários disponíveis.

3- O paciente seleciona o médico, a especialidade e um horário desejado.

4- O paciente confirma a consulta.

5- O sistema valida a disponibilidade, registra o agendamento e envia uma notificação de confirmação.

## Caso de Uso 2: Gerenciar Agenda
Este caso de uso permite que o atendente controle e organize a agenda de agendamentos.
## Ator Principal: Atendente
## Objetivo: O atendente precisa gerenciar, reagendar ou cancelar consultas de pacientes.
## Pré-condições:
O atendente deve estar autenticado e ter permissões adequadas.
## Fluxo Principal:
1- O atendente acessa o sistema com suas credenciais.

2- O sistema verifica as permissões do atendente.

3- O atendente acessa o painel de gerenciamento da agenda.

4- O atendente pode visualizar a agenda por dia, semana ou médico.

5- Para um agendamento, ele pode reagendar, cancelar ou marcar a presença do paciente.

6- O sistema atualiza a agenda e notifica as partes envolvidas, se aplicável.

## Caso de Uso 3: Visualizar Histórico do Paciente
Este caso de uso permite que o médico acesse o histórico de consultas e dados do paciente para um atendimento mais completo.
## Ator Principal: Médico
## Objetivo: O médico quer consultar o histórico de saúde do paciente antes e durante a consulta.
## Pré-condições:
O médico deve estar autenticado. O paciente deve ter histórico de consultas no sistema.

## Fluxo Principal:
1- O médico acessa o sistema.

2- O médico busca o paciente por nome ou código.

3- O sistema exibe o perfil do paciente.

4- O médico acessa o histórico de consultas do paciente, incluindo data, hora e motivo.

5- O médico pode ver as informações de saúde básicas do paciente, como alergias e medicamentos.


-------------------

<img width="360" height="568" alt="image" src="https://github.com/user-attachments/assets/82b57ecf-9cf1-46a8-a223-08f8aceade94" />

