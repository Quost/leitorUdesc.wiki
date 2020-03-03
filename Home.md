Projeto Leitor de Código de Barras Ionic® 

O projeto visa criar um leitor de código de barras através da câmera de dispositivos móveis que seja compatível com o sistema Android® e iOs®. 

A geração do aplicativo será através do Ionic® que é um framework que visa converter aplicações HTML para apps nativos. 

Dependências 

Para instação do Ionic® é necessário ter instalado o Node.js®.  

Será necessário utilizar o plugin BarcodeScanner da Adobe® PhoneGap™. 

Para gerar o APK para Android® é necessário ter instalado o Android Studio®. 

Instalação 

No Windows® 

No terminal do Windows®, rodar o seguinte comando. 

npm install -g @ionic/cli 

Aguardar o download dos arquivos. 

No Linux 

No Linux o procedimento é semelhante, deve-se apenas ser instalado o npm através do comando: 

sudo apt-get install npm 

Para então instalar o Ionic: 

sudo npm i -g @ionic/cli 

Iniciar um novo aplicativo 

No terminal, navegar até a pasta onde será criado a estrutura de arquivos do Ionic®. A linha de comando abaixo para exemplificar: 

cd c:\dev\ 

Estando no diretório desejado, rodar o comando para criação da estrutura: 

ionic start nomeDoApp 

O framework JavaScript usado pelo Ionic® é o AngularJS.  

O Ionic® oferece alguns modelos para iniciar um novo projeto como: 

Tabs: iniciar um projeto com uma interface em abas; 

Sidemenu: iniciar um projeto com um menu de navegação lateral na área de conteúdo. 

Blank: iniciar um projeto em branco; 

List: iniciar um projeto com uma lista; 

My-first-app: Uma aplicação de exemplo que constrói uma galeria a partir das imagens da câmera; 

Conference:  Uma aplicação completa que demonstra tudo o que o Ionic® pode criar. 

Instalação do plugin Barcode Scanner 

Para o download plugin Barcode Scanner utiliza-se os seguintes comandos na pasta da aplicação: 

ionic cordova plugin add phonegap-plugin-barcodescanner 

npm install @ionic-native/barcode-scanner 

Visualização do aplicativo 

Para rodar o aplicativo diretamente no navegador do computador deve-se navegar até a pasta da aplicação pelo terminal e digitar o comando: 

ionic serve 

Geração do APK Android® 

Para gerar o APK para Android® é necessário ter instalado o Android Studio®, junto ao mesmo, instalar o kit de desenvolvimento de software Android SDK. 

Utilizar então a seguinte sequência de comandos: 

ionic build 

ionic capacitor add android 

npx cap sync 

npx cap open android 

O último comando abrirá o Android Studio®.  

Ao abrir o programa, ir em “Build”, depois em “Generate APK” 

Dicas para trabalho colaborativo através do GitHub 

Configurando acesso remoto ao seu GitHub 

Para configurar o acesso ao seu perfil do GitHub, deves criar uma conexão remota exemplificada a seguir: 

git remote add origin https://github.com/nomeusuario/repo 

Repositórios 

Para criar um repositório, utiliza-se o comando: 

 git init <diretório do projeto>       

Exemplo: guit init /home/projeto 

A execução do mesmo criará um novo subdiretório .git no diretório de trabalho atual. 

Utilizando o exemplo anterior, onde você tem um repositório chamado projeto, vamos supor que você criou dentro dele uma pasta chamada textos e dentro desta, criou um arquivo texto.txt. Caso for de seu interesse que todos os textos sejam salvos, convém adicionar a pasta “textos” (utilizando caminho relativo) em seu repositório, para isso utiliza-se o comando: 

 git add -A <pasta e/ou arquivos>     Exemplo: git add -A /textos 

Por fim, o próximo passo tende a ser registrar as alterações que foram feitas no repositório, e para isso temos o seguinte comando: 

git commit -m “<mensagem do commit>”      

Exemplo: git commit -m "Corrigidos erros de digitação na documentação" 

Clonando um repositório 

Caso for de seu interesse obter uma cópia de um determinado repositório, podes realizar com os seguintes passos: 

Acessar a página principal do repositório que desejar clonar. 

Quando você estiver na página principal do repositório, você verá um botão “Fork” no seu lado superior direito da página, abaixo do seu ícone de usuário, clique neste botão para iniciar o processo de fork (que é como se fosse criada uma cópia do repositório para sua conta). Dentro da janela do seu navegador, você receberá um feedback de que está concluído este processo.  Feito isso, poderás realizar uma cópia do projeto. O código para tal ação é: 

git clone <url do diretório a ser clonado>  

Exemplo: git clone https://github.com/user/repo 

Criando uma ramificação do projeto 

Usar uma branch (fazer uma ramificação) permite isolar o trabalho de desenvolvimento sem afetar outras branches no repositório e podem ser usados para por exemplo desenvolver recursos, corrigir erros ou então testar novas ideias com segurança.  

Cada repositório tem uma branch padrão normalmente chamada de branch master e pode ter várias outras branches. Você pode mesclar branches usando uma pull request (conceituada mais adiante). 

Como criar uma branch do projeto que eu clonei, por exemplo? 

git checkout –b <nome desejado para a branch>      

Exemplo: git checkout -b branchTeste 

Mesclando alterações de seu projeto 

Quando estás trabalhando em um projeto seu, mesclar as alterações e subir elas ao GitHub é mais fácil... Para tal, deves ter realizado já a conexão remota conforme descrito no tópico “2.1 Configurando acesso remoto ao seu GitHub”, deves também ter realizado os procedimentos descritos no tópico “2.2 Repositórios” seguido do comando mágico: 

git push -all <nome dado a conexão remota> <nome da branch> 

Exemplo: git push -all origin 

Por fim deverás apenas logar-se com suas credenciais do GitHub, para confirmar que é você. Possivelmente serás solicitado de forma semelhante ao exemplo que segue: 

Username for 'https://github.com': <seu usuário GitHub aqui> 

Password for 'https://user@github.com': <sua senha do GitHub aqui> 

Trabalhando em conjunto: solicitações para mesclar mudanças 

As pull requests permitem que você informe outras pessoas sobre as alterações das quais você fez em uma branch de um repositório no GitHub. Depois que uma pull request é aberta, você pode discutir e revisar as possíveis alterações com colaboradores e adicionar commits de acompanhamento antes que as alterações sejam mescladas com a branch master.  

Depois de dar um push em sua branch, estarás apto a mesclar a mesma, e através do github, acessando sua branch verás uma opcção de pull request... 

Após inicialização de uma pull request, você verá uma página de revisão que mostra uma visão geral de alto nível das alterações entre seu branch (o branch de comparação) e o branch base do repositório. É possível adicionar um resumo das alterações propostas, revisar as alterações feitas pelos commits, adicionar etiquetas, marcos e responsáveis, bem como fazer @menção a contribuidores individuais ou equipes. 

Feito isso, cabe ao criador do projeto aceitar ou não sua solicitação de mesclagem de conteúdo. 

Page Break
 

 Trabalhando com HTML e SCSS no IONIC 

Após criar um novo projeto ionic, já descrito em capítulos anteriores, foi adicionado alguns componentes para a interface do leitor de código de barras. 

HTML: 

No header: Uma barra com TÍTULO E ÍCONE DA IMAGEM DA UDESC. Segue abaixo o código. 
<ion-title color="secondary">UDESC</ion-title> 

<ion-icon size="large" class="ion-align-self-center ion-padding-start" slot="start" src="/assets/icon/logomarca.svg"></ion-icon> 
 

No corpo da página: Imagem do código de barrras do patrimônio, texto descritivo e botão que encaminha para a câmera para inicializar a leitura de código de barras. 
<img class="img" src="/assets/placa-patrimonio.svg" /> 

 
<ion-text class="ion-margin-top text-center">Pressione o botão para iniciar a leitura do código de barras seguindo os padrões UDESC</ion-text> 
 

<ion-button color="secondary" expand="block" (click)="scan()"><p color="secondary">Escanear</p></ion-button> 

 

SCSS: 

 

Referências 

Barcode Scanner – Ionic Documentation. Disponível em: <https://ionicframework.com/docs/native/barcode-scanner>. Acesso em: 26 fev. 2020. 

 

DUDLER, Roger. Git – guia prático – sem complicação. Disponível em: <https://rogerdudler.github.io/git-guide/index.pt_BR.html>. Acesso em: 26 fev. 2020. 

 

Publicação Google Play / Play Store - Loja do Google, 2020. Disponível em: <https://suporte.fabricadeaplicativos.com.br/hc/pt-br/articles/200935309-Publica%C3%A7%C3%A3o-Google-Play-Play-Store-Loja-do-Google>. Acesso em: 26 fev. 2020. 

 

Guit --fast-version-control – Ionic Documentation. Disponível em: <https://git-scm.com/doc>. Acesso em: 26 fev. 2020. 

 

Ajuda do GuitHub – GitHub Documentation. Disponível em: <https://help.github.com/pt/github/collaborating-with-issues-and-pull-requests/proposing-changes-to-your-work-with-pull-requests>. Acesso em: 27 fev. 2020. 

 

UI Components: https://ionicframework.com/docs/components 

 

Gerando APK: https://www.youtube.com/watch?v=tYSebyHsa5k&feature=youtu.be  

 

 