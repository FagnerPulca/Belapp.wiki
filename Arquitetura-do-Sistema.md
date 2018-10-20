# 1. Introdução
Neste documento  você encontra  a apresentação da arquitetura práticas recomendadas que vai ser utilizada na implementação do sistema bem como restrições seguidas no projeto.

# 2. Arquitetura
O padrão de arquitetura escolhido para o projeto foi o MVP (Model View Presenter). Esse padrão divide o código entre as camadas Model, View e Presenter:  

View é responsável por manipular os eventos da interface do usuário e gerenciar os elementos que serão mostrados para o usuário. 

Model é responsável por manipular os dados que serão guardados pela aplicação, o que inclui fazer as validações necessárias antes que esses dados possam ser cadastrados no banco de dados do aplicativo. 

Presenter que  assume o papel de mediador entre a Model, a View no qual deverá receber da View as informações passadas pelo usuário e enviar para a Model a fim de manipular os dados antes que possam ser atualizados no banco de dados, ou ainda requisitar os dados para o banco e enviar para a View, para que esses dados possam ser visualizados pelo usuário. 

Apesar de seguirmos o padrão MVP em todo projeto em alguns casos pontuais poderá ser tolerada uma pequena variação que não afete drasticamente o projeto de acordo com as regras de negócio de modo  a adaptar o modelo puro do MVP. 
***
# 2.1 visão geral
![](https://github.com/FagnerPulca/Belapp/blob/master/visao.png)

# 3. Restrições
Vai se adotado o padrão MVP para uma melhor organização do código que por definição fornece uma  divisão de tarefas fundamental para organização e testes do projeto.
E ainda vai ser adotado java como linguagem de programação, o XML como linguagem de marcação e adotado para persistência de dados a tecnologia NoSQL do firebase. Para o  ambiente de desenvolvimento Android Studio. Para o controle e versão o github.

# 4 Implementação
Na implementação, cada uma das camadas do padrão escolhido será representada através de pacotes com ajuda da estrutura definida pelo  ambiente de desenvolvimento AS. Na View(Visualização) deverá conter as activities (classes gerenciadoras de interface com o usuário) Fragments, Dialogs, Widgets e Adapters. De acordo com os padrões de desenvolvimento Android, os arquivos XML devem ficar em uma pasta separada das classes Java e por isso, apesar dos arquivos XML também integrarem a camada View, eles deverão ficar em um pasta separada, fora do pacote View. O pacote Presenter deverá conter as classes da camada Presenter Ela será responsável por capturar as ações do usuário com a view, capturar os dados da Model e devolver para a view através do conceito de  interfaces.  Já no pacote referente ao Model deverá conter as classes da camada Model que vai fazer interação com a base de dados no caso NoSQL firebase que tem as vantagens de  ser flexível e escalonável para armazenar e sincronizar dados.


