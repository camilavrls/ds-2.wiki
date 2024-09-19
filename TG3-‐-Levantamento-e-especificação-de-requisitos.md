# Especificação Complementar

## Histórico de Revisões

| Versão | Data       | Descrição                                      | Autor                                |
|--------|------------|------------------------------------------------|--------------------------------------|
| 1.0    | 16/09/2024 | Primeira versão da especificação complementar  | Allan, Camila, Guilherme e Pedro     |
| 1.1    | 19/09/2024 | Adição das Regras de Negócio                   | Allan, Camila, Guilherme e Pedro     |

## Introdução
Este documento detalha os requisitos funcionais e não funcionais, além das regras de negócio do sistema para gerenciamento de tarefas domésticas em uma república, complementando os casos de uso realizados anteriormente.

## Requisitos Funcionais

### Gestão de Tarefas:
- O sistema deve permitir que usuários administradores criem e editem tarefas, além de visualizar e concluir tarefas, funções que devem ser comuns a todos os usuários.
- Permitir que administradores atribuam tarefas a usuários.
- Possibilitar aos usuários que anexem fotos como comprovação de conclusão de tarefas.

### Sistema de Notificações:
- Enviar notificações push para o usuário quando uma nova tarefa for atribuída a ele.
- Notificar outros moradores da casa quando uma tarefa for concluída. (Ex: Rafael concluiu a tarefa “Lavar Banheiro”).

### Visualização de Calendário:
- O sistema deve exibir um calendário na página inicial, para que o usuário possa escolher para qual dia deseja visualizar as tarefas, podendo ver tarefas dos dias anteriores, atuais e próximos, ajudando na gestão de tempo e organização do usuário.
- O calendário deve funcionar também como um histórico de tarefas, levando o cliente para uma lista de todas as tarefas que ele tinha/tem no dia selecionado no calendário.

### Envio de Feedbacks:
- O sistema deve exibir a cada 15 dias um pop-up pedindo que o usuário avalie a experiência de utilização do aplicativo, caso ele ainda não tenha avaliado.
- Além de poder avaliar com 5 estrelas, a avaliação deve conter um espaço para comentários, em que o cliente pode escrever livremente.
- O sistema deve avisar ao cliente que essa avaliação está sincronizada com a loja de aplicativos do seu sistema operacional, e que o feedback será postado também na loja.
- O pop-up deve dar a opção para o cliente avaliar depois, caso não queira avaliar no momento.

## Requisitos Não Funcionais

### Segurança/Controle de Acesso:
- O sistema deve somente permitir o login de usuários autenticados.
- Deve diferenciar permissões de usuários (administradores e não administradores).
- O sistema deve permitir que o usuário cadastre um número de telefone para a verificação de duas etapas ao logar em um novo dispositivo.
- Deve retirar todos os metadados das fotos anexadas antes de enviar ao banco de dados.

### Usabilidade:
- Interface simples e intuitiva, fácil de usar mesmo para usuários inexperientes.
- Acessibilidade para pessoas com deficiências visuais, auditivas ou motoras, em conformidade com normas de acessibilidade.

### Confiabilidade:
- O sistema deve ter alta disponibilidade e baixo índice de falhas.
- Garantir que as notificações sejam entregues apenas para as pessoas necessárias.
- Garantir que as notificações sejam entregues no momento correto, evitando descasamento entre conclusões de tarefa e aviso de conclusões.
- Garantir que as tarefas listadas pelo calendário sejam exatamente as atribuídas para o usuário no dia selecionado.

### Desempenho:
- O sistema deve ser leve, funcionando de forma eficiente sem consumir muita memória ou dados.
- Garantir que o envio de fotos ocorra sem problemas de upload.
- Listar as tarefas de maneira rápida, no máximo 1 segundo de loading na tela, evitando que o cliente precise esperar muito.

### Compatibilidade:
- O sistema deve ser disponibilizado nas lojas dos principais sistemas operacionais, Android e iOS, sendo a mesma versão do aplicativo para ambos, evitando disparidade entre SOs.
- O aplicativo precisa ser responsivo e garantir o bom layout tanto para smartphones quanto para tablets.

### Escalabilidade:
- O sistema deve permitir muitos acessos, inclusive simultâneos. <br>
Pensando que temos 8,4 milhões de jovens no Brasil morando em repúblicas, se 1 a 5% desses jovens utilizarem o nosso aplicativo, precisaremos de suporte inicial para 84.000 a 420.000 usuários, podendo rever a infraestrutura da aplicação à medida que o negócio cresce.

### Privacidade:
- Garantir a conformidade com legislações de proteção de dados, como a LGPD no Brasil.

## Regras de Negócio
1. Apenas usuários autenticados podem acessar o sistema, com autenticação em duas etapas para novos dispositivos e diferenciação entre permissões de administradores e usuários comuns.
2. Somente administradores podem criar, editar e atribuir tarefas aos demais usuários.
3. Somente o usuário para quem a tarefa foi atribuída pode marcá-la como concluída.
4. O administrador deve ter acesso à foto anexada pelos usuários para garantir que a tarefa foi concluída corretamente.
5. As notificações devem ser enviadas automaticamente quando uma tarefa for atribuída e quando uma tarefa for concluída.
6. O calendário deve permitir a visualização de tarefas de qualquer data.
7. O sistema deve solicitar feedback a cada 15 dias para usuários que ainda não avaliaram, sincronizando essa avaliação com a loja de aplicativos e permitindo adiar a avaliação.
8. O sistema deve automaticamente remover os metadados das fotos anexadas e garantir o armazenamento dos dados dos usuários de acordo com a lei de proteção de dados vigente no país em que o usuário está utilizando o aplicativo.
9. O sistema deve estar em conformidade com as normas de acessibilidade ditadas pelo WCAG.
10. O aplicativo deve ter a mesma interface em iOS e Android, para evitar disparidade visual entre sistemas operacionais.
