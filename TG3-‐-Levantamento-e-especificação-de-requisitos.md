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

* **Requisitos funcionais paciente:**
<img width="372" height="463" alt="image" src="https://github.com/user-attachments/assets/8585c51f-80e5-4843-80c1-4e81f1101723" />

(OBS: Para melhor descrição acesse nossa especificação suplementar)

* **Requisitos funcionais médico:**
<img width="343" height="252" alt="image" src="https://github.com/user-attachments/assets/05617c89-341e-44ae-942e-577db302d2ff" />

(OBS: Para melhor descrição acesse nossa especificação suplementar)

* **Requisitos funcionais atendente:**
<img width="390" height="480" alt="image" src="https://github.com/user-attachments/assets/61362a32-1f38-433e-a6bd-f253730510b8" />

(OBS: Para melhor descrição acesse nossa especificação suplementar)

* **Requisitos funcionais plano de saúde:**
<img width="545" height="240" alt="image" src="https://github.com/user-attachments/assets/881a0c67-4c1a-4622-913a-ead9ab00767b" />

(OBS: Para melhor descrição acesse nossa especificação suplementar)

# 4. Crie seções para descrever os requisitos não funcionais.

### Segurança
* Toda utilização requer autenticação do usuário.
* Médicos e atendentes devem ter autenticação em dois fatores.
* Dados sensíveis devem estar criptografados.
* O sistema deve estar em conformidade com a LGPD, garantindo privacidade e consentimento dos pacientes.

### Usabilidade - Fatores Humanos

* O paciente deve ser capaz de visualizar claramente as informações em telas de computador ou dispositivos móveis.
* O texto deve ter tamanho e contraste suficientes para leitura em diferentes distâncias e dispositivos.

Velocidade, facilidade de uso e processamento com baixa taxa de erros são de suma importância na marcação de consultas médicas. O paciente deseja agendar ou cancelar rapidamente, caso contrário poderá abandonar o processo ou entrar em contato por outros canais, o que compromete a experiência de atendimento.
O médico ou atendente muitas vezes está focado no paciente presencial ou em outras tarefas, e não na tela do sistema. Portanto, sinais e alertas devem ser informados também por notificações sonoras ou visuais destacados, e não apenas por mensagens de texto.

### Confiabilidade - Facilidade de recuperação

Caso ocorrer uma falha no uso de um serviço externo (como autorização de convênio, integração de pagamento), o sistema deve buscar uma solução local, como salvar o agendamento em fila de processamento ou permitir o agendamento como particular temporariamente. Dessa forma, o processo do paciente não é interrompido e pode ser finalizado posteriormente.

### Desempenho

O sistema de Agendamento Médico deve garantir agilidade e estabilidade em todas as operações, de modo a proporcionar uma boa experiência para pacientes, médicos e atendentes. O tempo de resposta para consultas de agenda deve ser rápido, atendendo a um limite de até 2 segundos em 95% dos casos, de forma que o usuário consiga visualizar os horários disponíveis sem um longo tempo.


# 5.Crie uma seção para descrever regras de negócio.

### Paciente
* O paciente pode cancelar a consulta até 24 horas antes do horário marcado.
* Cada paciente deve possuir cadastro único no sistema.
* Pacientes menores de idade devem estar vinculados a um responsável legal.

### Médico
* O médico pode bloquear horários de sua agenda, mas deve manter uma disponibilidade mínima semanal definida pela clínica.
* O médico pode acessar o prontuário de pacientes que tenham uma consulta previamente agendada com ele, permitindo revisar histórico e exames antes do atendimento.
* O registro de atendimento deve conter informações mínimas obrigatórias (diagnóstico, prescrição ou observações).

### Atendente
* O atendente pode marcar, alterar ou cancelar consultas em nome do paciente.
* O atendente deve validar o convênio antes de confirmar a consulta.
* Apenas o atendente pode efetuar alterações administrativas na agenda do médico, mediante autorização.

### Sistema
* O sistema deve enviar notificações automáticas em 24h e 2h antes da consulta.
* Em caso de falta do paciente, após 3 ocorrências consecutivas, o paciente deve sofrer bloqueio temporário de reagendamento.
* O sistema deve registrar log de todas as alterações feitas em agendas, consultas e prontuários, para auditoria.