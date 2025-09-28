# 1. Os requisitos do sistema devem ser formalizados em uma especificação de requisitos.
Este documento apresenta a Especificação Suplementar do Sistema de Agendamento Médico, descrevendo os requisitos funcionais, não funcionais e regras de negócio. Ele foi elaborado de acordo com todo o processo construído anteriormente (personas, fluxos de processo, protótipo inicial) e agora reflete uma prévia definida em equipe.

[📄 Especificação Suplementar (PDF)](https://github.com/Beatriz-sol/Gerenciamento-de-Agendamento-Medico---DS2/raw/main/TG3/Especifica%C3%A7%C3%A3oSuplementar.pdf)


# 2. O template dos requisitos suplementares deve ser utilizado para construir a especificação.
O formato criado, foi seguido de acordo com o modelo de Especificação Suplementar, analisando as seguintes partes:

* Histórico de Revisões
* Introdução
* Requisitos Funcionais 
* Requisitos Não Funcionais 
* Regras de Negócio

# 3. Crie uma seção para descrever os requisitos funcionais. Esses requisitos podem ser descritos utilizando casos de uso.
usecaseDiagram
title Sistema de Agendamento Médico — Visão Geral (Todos os Atores)

actor Paciente
actor Medico as "Médico"
actor Atendente
actor Plano as "Plano de Saúde"
actor Notif as "Serviço de Notificação"
actor Tele as "Plataforma de Teleconsulta"

(Painel do Paciente) as UC0
(UC-01 Cadastrar-se) as UC1
(UC-02 Autenticar-se) as UC2
(UC-03 Agendar consulta) as UC3
(UC-04 Reagendar/Cancelar) as UC4
(UC-05 Receber notificações) as UC5

(Painel do Médico) as UCM0
(UC-06 Gerenciar agenda) as UCM6
(UC-07 Registrar atendimento) as UCM7
(UC-08 Emitir documentos) as UCM8

(Painel do Atendente) as UCA0
(UC-09 Gerenciar pacientes) as UCA9
(UC-10 Gerenciar consultas) as UCA10
(UC-11 Validar convênios) as UCA11
(UC-12 Gerar relatórios) as UCA12
(UC-13 Gerenciar usuários/permissões) as UCA13

(UC-15 Validar consulta para autorização) as UC15
(UC-16 Retornar status da autorização) as UC16

(Agendar/Cancelar/Alterar - Notificar) as N1
(Abrir sala de teleconsulta) as T1

%% Ligações principais por ator
Paciente --> UC0
Paciente --> UC1
Paciente --> UC2
Paciente --> UC3
Paciente --> UC4
Paciente --> UC5

Medico --> UCM0
Medico --> UCM6
Medico --> UCM7
Medico --> UCM8

Atendente --> UCA0
Atendente --> UCA9
Atendente --> UCA10
Atendente --> UCA11
Atendente --> UCA12
Atendente --> UCA13

Plano --> UC16

%% Relações include/extend entre casos
UC3 .> UC15 : <<include>>     %% Agendar consulta inclui validar convênio
UCA11 .> UC15 : <<include>>    %% Validação feita pelo atendente também inclui a autorização
UC15 --> UC16                  %% Serviço do convênio retorna status de autorização

UC3 .> N1 : <<include>>       %% Ao agendar, o sistema agenda notificações
UC4 .> N1 : <<include>>       %% Ao reagendar/cancelar, reprograma notificações
UC5 <-- Notif                  %% Serviço de Notificação entrega lembretes ao paciente

UC3 .> T1 : <<extend>>        %% Se for teleconsulta, estende para abrir sala
T1 <-- Tele                    %% Plataforma de teleconsulta provê a sala/ligação

%% Observações “macro” (agrupamentos lógicos)
rectangle "Fluxos do Paciente" as R1 {
  UC0
  UC1
  UC2
  UC3
  UC4
  UC5
}

rectangle "Fluxos do Médico" as R2 {
  UCM0
  UCM6
  UCM7
  UCM8
}

rectangle "Fluxos do Atendente" as R3 {
  UCA0
  UCA9
  UCA10
  UCA11
  UCA12
  UCA13
}

rectangle "Integrações" as R4 {
  UC15
  UC16
  N1
  T1
}


# 4. Crie seções para descrever os requisitos não funcionais.

# 5.Crie uma seção para descrever regras de negócio.