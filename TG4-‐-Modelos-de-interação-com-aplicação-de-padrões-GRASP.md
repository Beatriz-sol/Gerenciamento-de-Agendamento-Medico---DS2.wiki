# Diagrama de sequência de projeto, considerando o caso de uso principal do sistema
<img width="975" height="777" alt="image" src="https://github.com/user-attachments/assets/04d15548-e5ba-49af-96b7-d06dd02cb47f" />
Descreva como os padrões foram aplicados e o motivo de sua utilização.

# Padrões GRASP - responsabilidades aos objetos

## Controlador

### O padrão Controlador foi aplicado por meio da classe ControleDeAgendamento, que atua como intermediária entre a interface de agendamento e as regras do caso de uso. Essa classe é responsável por coordenar todas as ações do processo de agendamento, incluindo solicitar as disponibilidades da agenda médica, confirmar o slot selecionado, criar o objeto Consulta e acionar o envio de notificação.
Dessa forma, o ControleDeAgendamento centraliza a lógica de aplicação e evita que a interface assuma responsabilidades de domínio.

## Criador

### A responsabilidade de criação do objeto Consulta foi atribuída ao RepositórioConsulta, pois ele já possui as informações necessárias para persistir a instância, gerar o identificador e está fortemente relacionado ao ciclo de vida da consulta. O controle cria apenas a solicitação inicial, enquanto o repositório cria a consulta final ao salvá-la.

## Especialista na Informação

### A verificação de disponibilidade e o bloqueio do horário foram delegados ao AgendaMedico, que é o especialista em armazenar e manter os dados de horários disponíveis. Da mesma forma, a responsabilidade por salvar e recuperar a consulta foi atribuída ao RepositórioConsulta, especialista em persistência.
O envio da confirmação ao paciente é responsabilidade do ServicoNotificacao, que conhece o mecanismo adequado de envio.

# Motivo de aplicação

## Controlador

### Motivo da aplicação: centraliza a lógica de negócio, evita que a interface execute regras do domínio e facilita a manutenção, pois o fluxo do caso de uso fica concentrado em um único ponto.

## Criador

### Motivo da aplicação: o padrão Criador recomenda que a criação seja feita por uma classe que usa ou armazena o objeto, reduzindo dependências e garantindo maior coesão no processo de persistência.

## Especialista na Informação

### Motivo da aplicação: garante que cada responsabilidade seja atribuída ao objeto que realmente possui as informações necessárias, resultando em menor acoplamento e maior precisão no fluxo de dados.