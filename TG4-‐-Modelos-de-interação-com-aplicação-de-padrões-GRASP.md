## Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.
O caso de uso principal do sistema é o caso de uso de "Check-in de Tarefa", o morador abre o aplicativo, seleciona uma tarefa e marca como concluída, anexando uma foto como comprovação. O sistema salva a tarefa concluída, move-a para a lista de finalizadas e envia uma notificação aos outros moradores, informando sobre a conclusão. Esse fluxo garante que a tarefa seja registrada e comunicada de forma segura e eficiente.
<br>
<img width="1072" alt="image" src="https://github.com/user-attachments/assets/29a1ddc6-3dd5-4108-9c4b-d9269614f62e">

## Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.
Para definir adequadamente responsabilidades, foram aplicados os seguintes padrões GRASP:

Controlador:
O objeto Aplicativo é responsável por coordenar as ações do usuário, receber a solicitação de check-in de tarefa, gerenciar a validação e autenticação, e encaminhar as solicitações ao servidor e demais serviços. Como controlador, ele centraliza o fluxo do caso de uso principal e garante que cada ação seja processada corretamente.
<br>

Especialista na Informação:
O objeto Servidor é o especialista que possui as informações necessárias para armazenar o status da tarefa e a foto do usuário. Ele recebe e processa os dados da tarefa e os armazena de forma segura. Esse padrão também é aplicado ao objeto Tarefa, que possui informações sobre o status da tarefa.
<br>

Fabricação (Invenção Pura):
O objeto de Notificação é uma classe de suporte criada para enviar notificações push aos moradores. Em vez de deixar essa função no aplicativo ou no servidor, a criação dessa classe mantém a coerência da aplicação e reduz o acoplamento dos objetos, mantendo o Princípio da Responsabilidade Única.
<br>

Variações Protegidas:
A estrutura do sistema prevê a possibilidade de variações, como a substituição do Serviço de Notificação por outro serviço. O uso de interfaces e de uma arquitetura com baixo acoplamento permite essas alterações sem impactar o funcionamento do sistema.
<br>

Acoplamento Baixo:
Ao manter as responsabilidades bem definidas, o sistema minimiza as dependências entre objetos. Por exemplo, o aplicativo não precisa conhecer os detalhes do armazenamento de dados ou da notificação, pois essas responsabilidades estão isoladas em classes específicas.

## Descreva como os padrões foram aplicados e o motivo de sua utilização.
Os padrões foram aplicados para garantir uma estrutura modular de baixo acoplamento, facilitando a manutenção e a evolução do sistema. O uso do Controlador no aplicativo centraliza as operações, o que facilita a coordenação das ações do usuário e a comunicação com outros componentes. A aplicação de Especialista na Informação preserva a clareza, enquanto a Fabricação cria uma separação lógica para funcionalidades como notificações. Por fim, os princípios de Acoplamento Baixo e Variações Protegidas suportam uma arquitetura que é resiliente a mudanças e escalável.