## Utilizar o diagrama de pacotes para representar a arquitetura do sistema do projeto.
![image](https://github.com/user-attachments/assets/dd18656d-52bf-4a30-8b61-213d8c3b90b1)

## Utilizar como base uma das arquiteturas apresentadas (camadas, limpa, microsserviços, etc).
O diagrama de pacotes apresentado adota a arquitetura em camadas para promover organização, escalabilidade e facilitar manutenções. Cada camada tem um propósito bem definido, com responsabilidades separadas entre a apresentação, controle, lógica de negócio, persistência e infraestrutura. Essa abordagem está alinhada às tecnologias pretendidas para o desenvolvimento, como Java no backend, Angular no frontend e AWS para infraestrutura em nuvem.

Na Camada de Apresentação, o pacote InterfaceUsuario gerencia a interação com os usuários, encaminhando solicitações para a Camada de Controle. Nessa camada, os pacotes ControladorTarefas e ControladorNotificacoes centralizam as requisições e delegam a lógica de negócio para os serviços adequados. A Camada de Lógica de Negócio é composta por ServicoTarefas, que valida e processa alterações em tarefas, e ServicoNotificacoes, que gera e publica mensagens no SNS (Simple Notification Service) para entrega aos usuários.

A Camada de Persistência encapsula o acesso ao banco de dados, com os pacotes RepositorioTarefas e RepositorioUsuarios, que garantem operações seguras e organizadas. A infraestrutura é gerida pelo pacote ConfiguracaoAWS, que configura conexões ao banco e armazenamento de arquivos, e pelo SNS, que gerencia tópicos e entrega notificações aos destinatários.

As conexões entre as camadas seguem o princípio de dependência unidirecional, promovendo baixo acoplamento. A lógica de notificações utiliza diretamente o SNS, reduzindo a complexidade do backend, enquanto a persistência interage com a infraestrutura para acessar recursos externos. Essa organização facilita a evolução do sistema, mantendo um design modular e eficiente.