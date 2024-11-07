## Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.
O caso de uso principal do sistema é o caso de uso de "Check-in de Tarefa", o morador abre o aplicativo, seleciona uma tarefa e marca como concluída, anexando uma foto como comprovação. O sistema salva a tarefa concluída, move-a para a lista de finalizadas e envia uma notificação aos outros moradores, informando sobre a conclusão. Esse fluxo garante que a tarefa seja registrada e comunicada de forma segura e eficiente.
<br>
![image](https://github.com/user-attachments/assets/b6c2065b-a80c-4f9e-a50b-8a3661b61e93)

## Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.
Para definir adequadamente responsabilidades, foram aplicados os seguintes padrões GRASP:

A Controller é definida como o padrão de Controlador e centraliza o fluxo do caso de uso, recebendo as interações do usuário e repassando responsabilidades para outros objetos. Ela gerencia e atualiza o status da Tarefa e sua associação com a Foto da tarefa concluída. Além disso, aciona o serviço de Notificação quando outras tarefas são concluídas por moradores.
<br>

A View é a interface com o usuário, definida como padrão de Indireção, e tem a responsabilidade de exibir as telas para o usuário, mostrando as opções disponíveis no aplicativo, como listar tarefas, concluir tarefas, entre outras. Esse padrão permite que a interface com o usuário seja uma camada intermediária, sem necessidade de conter lógica de negócios.
<br>

A Tarefa é definida como o padrão de Especialista na Informação e é responsável por armazenar e gerenciar as informações específicas de cada tarefa, mantendo os dados das tarefas dos moradores atualizados.
<br>

O objeto Foto segue o padrão de Fabricação (ou Invenção Pura) e é responsável por representar e armazenar a foto que foi anexada pelo usuário como comprovação de uma tarefa concluída. Esse padrão foi aplicado, pois a Foto foi criada para atender à necessidade de armazenar uma imagem como comprovação de uma tarefa, sem sobrecarregar o objeto Tarefa com responsabilidades adicionais.
<br>

O objeto Notificação é um envio de alertas e também segue o padrão de Indireção. Esse objeto tem a responsabilidade de enviar notificações aos outros moradores quando alguém conclui uma tarefa. Ele atua como intermediário para a comunicação de eventos aos usuários, isolando a funcionalidade de notificações do resto da lógica da aplicação.

## Descreva como os padrões foram aplicados e o motivo de sua utilização.
Os padrões foram aplicados para garantir uma estrutura modular de baixo acoplamento, facilitando a manutenção e a evolução do sistema. O uso do Controlador na Controller Indireçãoa as operações, o que facilita a coordenação das ações do usuário e a comunicação com outros componentes. A aplicação de Especialista na Informação em Tarefa preserva a clareza, enquanto o padrão Fabricação aplicado em Foto cria uma separação lógica para funcionalidades específicas, como o armazenamento de comprovações visuais das tarefas.
Além disso, o padrão Indireção foi aplicado em View e Notificação. A View atua como uma camada intermediária entre o usuário e a Controller, isolando a interface da lógica de negócios e permitindo futuras modificações na interface sem impactar o funcionamento central do sistema. A Notificação, por sua vez, aplica Indireção para gerenciar o envio de alertas aos moradores, mantendo a funcionalidade de notificações desacoplada da lógica do sistema.
