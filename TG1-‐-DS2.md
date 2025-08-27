# Sistema de gerenciamento de consultas médicas

## Concepção

### Problema ou oportunidade percebida:
O processo convencional de agendamento de consultas médicas, realizado principalmente por telefone, apresenta diversas dificuldades. Essa forma de agendamento pode gerar demora no atendimento, falhas na comunicação, falta de organização na agenda e grande número de pacientes que não aparecem na consulta, ou seja, ocasionando em prejuízos financeiros e desperdícios de horários. Diante disso, identificamos a oportunidade de desenvolver um sistema digital de gerenciamento de consultas médicas. Com ele, o paciente terá maior facilidade e autonomia para agendar suas consultas, enquanto os atendentes poderão organizar melhor os horários, aumentar a eficiência no processo e atender a um número maior de pacientes de forma estruturada.

## Razão ou justificativa para esta demanda:
O sistema de gerenciamento de consultas médicas justifica-se pela necessidade de melhorar as limitações do agendamento convencional por telefone, que normalmente demora, falha, apresenta falta de organização e muita das vezes o paciente esquece a consulta por não receber um "lembrete". A solução digital oferece maior autonomia e praticidade ao paciente, permitindo que ele agende, receba lembretes perto da consulta, cancele ou remarque consultas de forma simples, enquanto os atendentes têm acesso a uma agenda mais organizada e eficiente. Além disso, a interface possibilita a comunicação direta entre sistema, atendente e médico, exibindo o status atualizado de cada agendamento sem a necessidade de constantes retornos aos pacientes, garantindo assim mais agilidade, transparência e efetividade no atendimento.

## Descrição do produto de software que será produzido:
O produto será um sistema de software, projetado para gerenciar o agendamento de consultas médicas online. Ele permitirá que os pacientes realizem marcações, cancelamentos ou remarcações de forma simples e prática, enquanto os atendentes terão acesso a uma agenda organizada em tempo real. O sistema contará com recursos de notificação de status das consultas, relatórios personalizados e visualização clara da disponibilidade de horários. Além de otimizar a rotina dos atendentes, o software oferecerá maior autonomia e comodidade aos pacientes, promovendo eficiência, agilidade e transparência no processo de atendimento.

## Identifique os clientes, usuários e demais envolvidos/impactados com o produto:

## Clientes:
 * Hospitais;
 * Consultórios médicos;
 * Sistema de saúde publico;

### Usúarios:
* Pacientes ;
* Atendentes;
* Médicos; 

###  Demais envolvidos;
* Plano de saúde;

##   Principais critérios de qualidade para o produto:
* Usabilidade: Interface simples, fácil de usar até para usuários sem experiência tecnológica.
* Disponibilidade: Sistema acessível durante vinte e quatro horas, sete dias na semana.
* Segurança: Proteção de dados médicos e pessoais dos pacientes (LGPD).
* Desempenho: Resposta rápida para evitar atrasos.
* Confiabilidade: Garantir que agendamentos não sejam perdidos ou duplicados.
* Escalabilidade: Suporte a clínicas e especialidades conforme o sistema.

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

-------------------

<img width="360" height="568" alt="image" src="https://github.com/user-attachments/assets/82b57ecf-9cf1-46a8-a223-08f8aceade94" />

