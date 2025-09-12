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

------------------------------

## 2-) Caso de uso resumido:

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

### Plano de Saúde

* Validar Consulta para Autorização → Plano de saúde verifica se o paciente tem direito ao atendimento conforme seu plano.

1 e 2 ok
----------------------------------------

## 3-) Caso de uso crítico 

O caso de uso mais crítico identificado seria o agendamento, que tem como objetivo permitir que um paciente agende uma consulta médica de forma autônoma, validando disponibilidade do médico e registrando o compromisso na agenda.

* Atores principais: Paciente (primário).
* Atores secundários: Atendentes, médicos e plano de saúde.

**Pré-condições:**

* Paciente deve estar cadastrado e autenticado.
* Agenda do médico deve estar previamente disponível.

**Pós-condições:**

* Consulta registrada com ID único e status “Confirmada”.
* Notificação enviada ao paciente e ao médico.
* Agenda do médico atualizada de acordo com os agendamentos.

**Fluxo principal**

* Paciente acessa a área de agendamentos.
* Sistema exibe especialidades médicas e horários disponíveis.
* Paciente seleciona especialidade médica desejada e horário.
* Sistema valida disponibilidade do horário dentro da agenda do médico referente a especialidade.
* Paciente confirma agendamento.
* Sistema registra a consulta, gera um ID e envia notificação de confirmação por e-mail/SMS/entre outros aplicativos de mensagens.
* Agenda do médico é atualizada.

### **Fluxos alternativos**

A1 – Horário indisponível

Sistema identifica que o horário já foi preenchido.

Sistema sugere horários alternativos próximos.

Paciente escolhe novo horário → volta ao passo 5.

A2 – Paciente deseja reagendar imediatamente

Paciente seleciona outro horário antes de confirmar.

Sistema atualiza escolha → volta ao passo 5.

Exceções

E1 – Falha de conexão

Sistema exibe mensagem de erro.

Paciente pode tentar novamente após reconexão.

E2 – Falha no banco de dados

Sistema informa indisponibilidade temporária.

Agendamento não é concluído.

-------------------

<img width="360" height="568" alt="image" src="https://github.com/user-attachments/assets/82b57ecf-9cf1-46a8-a223-08f8aceade94" />

