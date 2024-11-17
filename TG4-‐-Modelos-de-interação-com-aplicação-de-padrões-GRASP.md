## Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.
O caso de uso principal do sistema é o caso de uso de "Check-in de Tarefa", o morador abre o aplicativo, seleciona uma tarefa e marca como concluída, anexando uma foto como comprovação. O sistema salva a tarefa concluída, move-a para a lista de finalizadas e envia uma notificação aos outros moradores, informando sobre a conclusão. Esse fluxo garante que a tarefa seja registrada e comunicada de forma segura e eficiente.
<br>
![image](https://github.com/user-attachments/assets/62a4bcd7-cfe0-4fa0-8a75-f89a7e10adfe)

## Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.
Para definir adequadamente responsabilidades aos objetos, foram aplicados os seguintes padrões GRASP:

O padrão de **Controlador** foi utilizado na Controller, que centraliza o fluxo do caso de uso, recebendo as interações do usuário e coordenando as responsabilidades entre os objetos. Ela gerencia a lógica do caso de uso, incluindo a criação da instância de Foto para anexar a imagem, a atualização do status da Tarefa e a criação da instância de Notificação para enviar alertas aos moradores. 

Além disso, a Controller segue o padrão **Criador** ao instanciar objetos como Foto e Notificação. A Foto, criada pela Controller quando o processo de check-in de tarefa é iniciado, representa a evidência visual de que uma tarefa foi concluída. Já a Notificação, também criada pela Controller, é responsável por enviar alertas aos moradores informando sobre a conclusão de uma tarefa. O padrão Criador foi utilizado porque a Controller possui as informações necessárias para instanciar esses objetos e delegar adequadamente suas funções.

O padrão de **Indireção** foi aplicado à View, que atua como uma camada intermediária para interagir com a Controller. Sua responsabilidade é exibir as telas para o usuário e repassar comandos recebidos, como acessar a lista de tarefas, iniciar o check-in de uma tarefa ou anexar uma imagem. A View não contém lógica de negócios, garantindo a separação de responsabilidades.

O padrão **Especialista na Informação** foi aplicado em dois contextos. A Tarefa, por exemplo, utiliza este padrão para armazenar e gerenciar suas próprias informações, como status e associações com outros objetos, como a Foto. Esse padrão assegura que os dados relacionados à Tarefa sejam gerenciados de forma centralizada. O Repositório de Tarefas, por sua vez, também segue o padrão Especialista na Informação, centralizando o acesso e a persistência das informações das tarefas. Ele gerencia consultas e atualizações de dados, isolando a lógica de persistência da lógica de negócios.

## Descreva como os padrões foram aplicados e o motivo de sua utilização.
A **Controller** centraliza a coordenação das interações entre o usuário, a interface e os objetos de negócio, seguindo o padrão Controller. Ela é responsável por gerenciar a lógica do caso de uso, incluindo a atualização do status das tarefas, a criação de instâncias de Foto e o envio de notificações. 

O **Repositório de Tarefas** foi introduzido para centralizar o acesso e a persistência dos dados das tarefas, seguindo o padrão Especialista na Informação. Ele permite que a Controller delegue as operações de consulta e armazenamento, garantindo baixo acoplamento e isolando a lógica de persistência da lógica de negócios. Esse repositório promove escalabilidade e facilidade de manutenção ao concentrar todas as interações com o armazenamento de dados em um único lugar. 

A **Tarefa** também teve o padrão Especialista na Informação aplicado, que armazena e gerencia as informações relacionadas às suas próprias propriedades, como status e associações com outros objetos (ex.: Foto). 

A **Foto** foi tratada como um objeto de negócio, representando uma evidência visual do trabalho concluído, e sua criação foi delegada à Controller, em conformidade com o padrão Criador. 

A **View** atua exclusivamente como uma interface intermediária, solicitando informações e enviando comandos à Controller, sem acesso direto às Tarefas, garantindo uma separação clara entre a lógica de apresentação e a lógica de negócios. 

A **Notificação**, por sua vez, também é um objeto de negócio, encarregado de comunicar eventos de conclusão de tarefas, sendo instanciada, pelo 

Essas decisões asseguram que cada componente tenha responsabilidades bem definidas, promovendo a reutilização e a modularidade.
