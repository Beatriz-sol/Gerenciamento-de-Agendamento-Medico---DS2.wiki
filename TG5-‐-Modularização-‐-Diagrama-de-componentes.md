# Uso do diagrama de componentes para representar módulos/componentes do sistema.

## Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes. Descreva o motivo de um componente estar conectado a outro.
<img width="755" height="466" alt="image" src="https://github.com/user-attachments/assets/9132a8f6-219c-43ad-8b7c-caba6b5ed29d" />

### User Interface – Autenticação
Antes de utilizar as funcionalidades do sistema, a interface do usuário necessita confirmar suas credenciais. O módulo de autenticação oferece os serviços de verificação e autorização.

### User Interface – Gerenciador de Exames
A interface deve exibir ao usuário seus exames e as ações disponíveis para cada um. Esses recursos são disponibilizados pelo Gerenciador de Exames.

### User Interface – Gerenciador de Agenda
A interface precisa apresentar ao usuário sua programação de exames. O Gerenciador de Agenda é responsável por fornecer essas informações.

### Autenticação – SGBD
O processo de autenticação depende dos registros de usuários armazenados para validar quem tenta acessar o sistema. O SGBD disponibiliza essas informações.

### Gerenciador de Exames – SGBD
O Gerenciador de Exames necessita consultar dados relacionados aos exames. Esses dados estão armazenados no SGBD.

### Gerenciador de Agenda – SGBD
O Gerenciador de Agenda precisa acessar as informações da agenda do hospital. O SGBD é responsável por manter esses registros.