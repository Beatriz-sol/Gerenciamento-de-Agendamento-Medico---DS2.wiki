# Diagrama de sequência de projeto, considerando o caso de uso principal do sistema
<img width="856" height="499" alt="image" src="https://github.com/user-attachments/assets/7c5478e8-95da-433c-9c0f-ba97a899a276" />

# Padrões GRASP - responsabilidades aos objetos

## Controlador

### O padrão Controlador foi aplicado por meio da classe ControleDeAgendamento, é o objeto responsável por receber e coordenar a requisição do caso de uso principal confirmaAgendamento() e delegar as tarefas para os objetos de domínio. Ele atua como fachada para os objetos internos do sistema.No diagrama controle de agendamento inicia o fluxo de obtenção de disponibilidade, recebe a confirmação final do paciente e, em seguida, coordena a sequência crítica: chama o bloqueiaHorario(), realiza o <<create>> da Consulta e chama o salvaConsulta().

## Criador

### A responsabilidade de criação do objeto Consulta foi atribuída ao controle de agendamento, pois ele já possui as informações necessárias para persistir a instância, gerar o identificador e está fortemente relacionado ao ciclo de vida da consulta.A criação é realizada pela mensagem <<create>> Consulta enviada do ControleDeAgendamento para o novo objeto Consulta, realizado após o bloqueio bem-sucedido do horário.

## Especialista na Informação

### O padrão Especialista na Informação foi aplicado para garantir que cada responsabilidade fosse atribuída ao objeto que detém o conhecimento informação para executá-la, resultando em um design de Alta Coesão e Baixo Acoplamento. As responsabilidades foram distribuídas da seguinte forma: o objeto Agenda do Médico foi definido como o especialista em gerenciar horários, sendo o único responsável por consultaDisponibilidade() e bloqueiaHorario(), pois ele armazena e mantém os dados de agendamento. De forma complementar, o Repositório Consulta é o especialista em persistência de dados, sendo encarregado exclusivamente de salvaConsulta() e geraNumeroDaConsulta(), isolando a lógica de acesso ao banco de dados. Por fim, o Notificador é o especialista no mecanismo de comunicação, assumindo a responsabilidade de enviarConfirmacao(). Dessa forma, evitou-se que classes como o ControleDeAgendamento ou a Interface de agendamento tivessem que manipular dados de agendamento ou de persistência, mantendo-as focadas em sua função principal de coordenação e apresentação, respectivamente.

### O design final do diagrama demonstra a aplicação eficiente destes princípios fundamentais:

### Baixo Acoplamento (Low Coupling): As dependências entre os objetos são minimizadas. O ControleDeAgendamento atua como um intermediário, isolando a Interface de agendamento dos detalhes de como a Agenda do médico ou o Repositório consulta trabalham. Por exemplo, a Interface não está acoplada à forma como a Consulta é salva.

### Alta Coesão (High Cohesion): Cada objeto tem um foco estrito e bem definido. O Repositório consulta se concentra apenas em persistência, e a Agenda do médico apenas em horários. Essa alta coesão torna as classes mais fáceis de entender, manter, e reutilizar em outros casos de uso.

# Motivo de aplicação
## Controlador
### Motivo da aplicação: Centraliza a lógica de negócio do caso de uso, garantindo que a Interface de agendamento permaneça simples (Baixo Acoplamento). Ele isola as regras do domínio, facilitando a manutenção e a rastreabilidade do fluxo.

## Criador
### Motivo da aplicação: O padrão Criador recomenda que a responsabilidade seja atribuída a uma classe que use ou agregue o objeto (o Controlador). Isso reduz o acoplamento, impedindo que classes de persistência (como o Repositório) fiquem acopladas à lógica de construção do objeto de domínio.

## Especialista na Informação
### Motivo da aplicação: O principal objetivo é alcançar um design de alta qualidade: atribui a responsabilidade ao objeto que detém o conhecimento (dados), resultando em Alta Coesão (objetos focados) e Baixo Acoplamento (dependências minimizadas).