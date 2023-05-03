## Sobre o apache

O Apache é um software de servidor web que é utilizado para hospedar sites, aplicativos e serviços na Internet, ele oferece uma ampla variedade de recursos avançados, como suporte a múltiplos domínios e endereços IP, balanceamento de carga, segurança e controle de acesso e é altamente configurável e extensível, permitindo que você personalize a configuração para atender às necessidades específicas do seu projeto

## Baixando e instalando 

Vamos instalar o apache 
> :warning: Lembrando que todos os comandos seram feitos em usuário root

Para isso vamos digitar o comando `apt install apache2 apache2-doc` que baixará e instalará o apache e a documentação do mesmo

![Captura de tela de 2023-03-23 15-11-38](https://user-images.githubusercontent.com/70353348/228032706-9ddf0e75-84ad-41b9-8816-db7064b75094.png)

Após a instalação se ocorrer tudo certo você poderá escrever o ip do seu servidor no navegador que será apresentado uma página como esta.

![Captura de tela de 2023-03-23 15-12-49](https://user-images.githubusercontent.com/70353348/229310284-d0a6d24d-7039-441a-8a39-fbf7b0b9c30a.png)

## Arquivos e pastas

Antes de configurar vamos na pasta onde está as configurações do apache digitando `cd /etc/apache2` e depois `ls` para listar.

![Captura de tela de 2023-03-23 15-14-37](https://user-images.githubusercontent.com/70353348/229371040-a067301c-da8d-4008-bc05-441de0efb074.png)

São nesses arquivos e pastas que vamos configurar o apache. Esses arquivos e pastas são:

**apache2.conf**: Este é o arquivo de configuração principal do Apache. Ele define as configurações globais do servidor, como o diretório raiz do servidor, os módulos carregados e as opções de log.

**ports.conf**: Este arquivo define as portas nas quais o servidor web Apache escuta as conexões.

**sites-available** e **sites-enabled**: Essas pastas contêm arquivos de configuração que definem os sites virtuais que o Apache pode servir. O diretório sites-available contém os arquivos de configuração para todos os sites virtuais disponíveis, enquanto o diretório sites-enabled contém links simbólicos para os arquivos de configuração que estão ativos.

**mods-available** e **mods-enabled**: Essas pastas contêm arquivos de configuração que definem os módulos do Apache que estão disponíveis e habilitados. O diretório mods-available contém os arquivos de configuração para todos os módulos disponíveis, enquanto o diretório mods-enabled contém links simbólicos para os arquivos de configuração dos módulos habilitados.

**envvars**: Este arquivo define as variáveis de ambiente usadas pelo Apache, como o usuário e o grupo sob os quais o servidor é executado.

**conf-available** e **conf-enabled**: Essas pastas contêm arquivos de configuração que são usados para definir opções globais do servidor ou módulos que não têm um arquivo de configuração dedicado. O diretório conf-available contém os arquivos de configuração para todas as opções globais ou módulos disponíveis, enquanto o diretório conf-enabled contém links simbólicos para os arquivos de configuração que estão ativos.

**magic**: é um arquivo de especificações de formato de arquivo usado pelo Apache e outros utilitários para determinar o tipo de conteúdo de um arquivo com base em seu conteúdo.

---

O arquivo de log do apache fica em **/var/log/apache2**

![Captura de tela de 2023-03-23 15-45-20](https://user-images.githubusercontent.com/70353348/229380650-ab4fcc78-5b30-4ca0-b510-639fbcef1599.png)


## Configurando

### Gerais

> :warning: Sempre que modificarmos um arquivo vamos reiniciar o serviço e ver o status de funcionamento do mesmo, pois se deixar isso para o final será mais difícil descobrir o erro caso tenha ocorrido algum.

> :warning: Para evitar muita repetição de código, toda vez que eu voltar nas pastas estarei utulizando o código `cd ..`, para entrar em uma pasta estarei usando `cd nome_da_pasta`, para abrir um arquivo `nano nome_do_arquivo`, para salvar o arquivo `Ctrl + O` e para sair do arquivo `Ctrl + X`.

Para começarmos a configurar vamos entrar na pasta **conf-enabled** e abrir o arquivo **charset.conf**

![Captura de tela de 2023-03-23 15-15-59](https://user-images.githubusercontent.com/70353348/229372061-0cfa4932-9863-466d-a0e2-49e2f00d3c8b.png)

Dentro desse arquivo é só apagar a `#` do **AddDefultCharset UTF-8**. Essa configuração faz com que o servidor reconheça caracteres especiais como letras com acento por padrão.

![Captura de tela de 2023-03-23 15-16-06](https://user-images.githubusercontent.com/70353348/229372064-636844ba-e7d7-48a5-9dd1-c5105d93f535.png)

Agora voltando na pasta do apache vamos modificar o arquivo **apache2.conf**. Em **Timeout**, que é o tempo que uma conexão do cliente permaneçe aberta, *onde deixar o tempo muito alto pode consumir recursos do servidor e afetar o desempenho*, nessa configuração irei colocar em 60 (*esse numero é o tempo em segundos*). 

![Captura de tela de 2023-04-02 16-14-03](https://user-images.githubusercontent.com/70353348/229374158-917afa88-335c-48ab-9b40-ee8ba613acc5.png)

![Captura de tela de 2023-04-02 16-14-14](https://user-images.githubusercontent.com/70353348/229374159-d066ac05-c880-4c5a-ad3c-165e103fca3c.png)

Agora em **MaxKeepAliveRequests** que é quantidade de solicitações que podem ser enviadas por uma única conexão mantida ativa, que ajuda a equilibrar o desempenho e o uso de recursos do servidor, deixei no meu o valor de 50

![Captura de tela de 2023-04-02 16-22-15](https://user-images.githubusercontent.com/70353348/229375793-f7216a7c-7835-4f14-8edb-f41d8b4e67aa.png)

Descendo mais um pouco no arquivo temos o **<Directory /usr/share>** onde nele tem o **Require all granted** iremos modificar para **Require all denied** ele define as configurações para o diretório */usr/share* no sistema de arquivos e nesse caso estamos negando o acesso de todas as requisições.

![Captura de tela de 2023-04-02 16-15-46](https://user-images.githubusercontent.com/70353348/229374161-7774b070-b21e-4719-94fe-d91b01fcb699.png)

Agora você pode salvar e fechar esse arquivo.

---

Para aplicar e certificar que está tudo certo em nossa configuração vamos digitar o seguinte comando `/etc/init.d/apache2 restart` para reiniciar e o comando `/etc/init.d/apache2 status` para conferirmos se tudo ocorre como o esperado.

![image](https://user-images.githubusercontent.com/70353348/229376991-47d1dc3b-9b07-4225-b912-091761eb19eb.png)

Como podemos ver está tudo Ok.

---

Agora vamos para a pasta **sites-available** que é onde fica os sites disponíveis, vemos na imagem que dentro dessa pasta tem dois arquivos, o **000-defult.conf** e o **default-ssl.conf**, iremos fazer uma cópia do **000-defult.conf** com o nome de **010-elvis.conf** com o código `cp 000-defult.conf 010-elvis.conf`.

![Captura de tela de 2023-03-23 15-25-44](https://user-images.githubusercontent.com/70353348/229377142-bdde0fb5-0707-4618-b430-ab26d0f2f668.png)

Vamos habilitar nossa configuração de site **010-elvis.conf** com o comando `a2ensite 010-elvis.conf`, e já reiniciamos e conferimos se está tudo ok. 

![Captura de tela de 2023-03-23 15-31-04](https://user-images.githubusercontent.com/70353348/229377826-150c587d-3658-4a65-983a-e78a289ae01e.png)

A configuração **000-defult.conf** vem habilitada por padrão por isso vamos desabilitar ela com o comando `a2dissite 000-defult.conf`, e já reiniciamos e conferimos se está tudo ok. 

![Captura de tela de 2023-03-23 15-31-59](https://user-images.githubusercontent.com/70353348/229377827-c6dc4117-7658-4456-973d-0e519415a019.png)

Como agora temos somente a nossa configuração ativa vamos modifica-la entrando no arquivo **010-elvis.conf**. A primeira coisa que vamos fazer é apagar a `#` de **ServerName www.exemple.com** e modificar a url para a ulr que iremos usar futuramente com DNS que será **www.elvis.com** e em **ServerAdmin webmaster@localhost** vou trocar pelo meu email **elvis.r@acad.ifma.edu.br**

![Captura de tela de 2023-03-23 15-32-33](https://user-images.githubusercontent.com/70353348/229377919-805d807c-e587-4079-9857-50ef53c66729.png)
![Captura de tela de 2023-03-23 15-33-43](https://user-images.githubusercontent.com/70353348/229377920-6b5a0bd0-8486-4380-8621-21b9bb45d6de.png)

Após essas modificações iremos reiniciar e testar se está tudo Ok.

![Captura de tela de 2023-03-23 15-34-02](https://user-images.githubusercontent.com/70353348/229377922-61bb9f34-ded9-443a-b7df-85b6f1d61c05.png)

### Adicionando site

Agora vamos trocar o site padrão que veio no apache para poder deixar nosso ambiente mais bonito, para isso vamos acessar o site https://html5up.net/ onde temos varios sites html para baixar.

![Captura de tela de 2023-03-21 21-27-56](https://user-images.githubusercontent.com/70353348/229378350-4621c116-fabd-4c5d-b7dd-485136e7f7b6.png)

Antes de baixarmos vamos primeiro deletar o site padrão, vamos para a pasta onde o site está o arquivo do site que é em `/var/www/html` e digitar o comando `rm index.html` que deletará o arquivo **index.html**

![image](https://user-images.githubusercontent.com/70353348/229379095-6dc2dbcf-9be9-41e6-8690-f1f2950048ab.png)

Vemos que não tem nada na pasta agora 

![image](https://user-images.githubusercontent.com/70353348/229379218-556da6b6-4dfa-4d25-96e6-b936863f0349.png)

Para baixarmos basta copiar o link de download do site e colar ele nesse comando (*você precisa está dentro da pasta /var/www/html para baixar dentro da pasta correta*) `wget --no-check-certificate link_de_download` no meu caso ficou `wget --no-check-certificate https://html5up.net/aerial/download`.

![image](https://user-images.githubusercontent.com/70353348/229379423-77e04ab7-bb22-4972-b8b9-79c0fcbf4d45.png)

Vemos que baixou um arquivo download, esse arquivo está compactado, para descompactar usaremos o código `unzip download`.

![image](https://user-images.githubusercontent.com/70353348/229379498-463cdf40-9c8f-4b68-b312-b28ef183fdeb.png)

![image](https://user-images.githubusercontent.com/70353348/229379591-b8ba611b-cbec-427c-b345-5eaac1ab1311.png)

Agora podemos ver os arquivos descompactados, observe que o arquivo download permaneceu vamos apaga-lo, já que não precisamos mais dele, usando `rm nome_do_arquivo`

![image](https://user-images.githubusercontent.com/70353348/229379705-bcab633f-c0fd-4a9f-b275-6374aa7ef60f.png)

Agora acessando nosso servidor pelo navegador vemos nossa nova página funcionando.

![image](https://user-images.githubusercontent.com/70353348/229379940-a399042d-b7b8-45fe-b855-7f8342a56bdc.png)

Caso queira modificar o site, é só mexer nos arquivos que baixou, eu fiz umas pequenas mudanças.

![image](https://user-images.githubusercontent.com/70353348/229380095-bbc326b8-7238-45f1-b6b2-da441a13b5bf.png)

Pronto agora finalizamos nossa configuração do apache.