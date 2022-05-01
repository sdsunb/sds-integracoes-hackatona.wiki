![/Instalacao-Go.Data-em-servidor/01.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/Instalacao-Go.Data-em-servidor/01.png "MarineGEO logo")

# Instalação Go.Data em servidor - 02/2022


## 1. Sobre este documento
Este documento tem como objetivo mostrar os passos para a instalação do Go.Data em servidor para Linux Ubuntu (20.04).

## 2. Pré-requisitos
Os pré-requisitos do computador para o funcionamento do Go.Data em servidor são:

* Sistema operacional 64 bits
* Linux Ubuntu versão 16.04 ou 20.04 (apenas LTS)
* Processador (2 núcleos) 2GHz (frequência de clock do processador em GigaHertz)
* Memória RAM: 4GB
* 60GB de Disco
* Firewall (Segurança)
* Servidor DNS (Domínio)

> **Nota**: estes são os requisitos **mínimos** para o funcionamento do Go.Data em um computador **dedicado** a este serviço. Estes requisitos também podem variar de acordo com o tamanho do fluxo de dados/quantidade de usuários ativos acessando essa instância.

## 3. Arquivos de instalação
Os arquivos de instalação da versão mais recente do Go.Data se encontram no endereço http://54.164.207.48:42000/x64/ . O nome do arquivo de instalação para Linux é **go-data-linux-x64 2.39.0.tar.gz**, onde 2.39.0 é a versão do Go.Data que pode ser diferente caso tenha uma versão mais nova disponível. Para baixá-lo, basta criarmos um diretório para armazená-lo:

`mkdir /godata/v2.39.0`

Agora basta entrar na pasta criada:

`cd /godata/v2.39.0`

E então baixar o arquivo com o wget:

`wget http://54.164.207.48:42000/x64/go-data-linux-x64\ 2.39.0.tar.gz`

> Nota: Atente-se pela versão mais atual do Go.Data e substitua no comando anterior.
Aguarde o download e então confira se o arquivo foi baixado corretamente:

`ls -l`

Após esse comando, deve ser possível encontrar o arquivo go-data-linux-x64 2.39.0.tar.gz listado dentro do diretório.


## 4. Instalação
### 4.1. Softwares pré-requisitos
#### 4.1.1. Node v14.x (Instalação recomendada via NVM (Node Version Manager))
Iremos iniciar atualizando a lista de pacotes e instalando o pacote build-essential:

`sudo apt update `

`sudo apt install build-essential -y`

Agora instale o NVM (checar a versão mais atual no [repositório do projeto](https://github.com/nvm-sh/nvm) e substituir neste comando):

`curl -o- `  
`https://raw.githubusercontent.com/creationix/nvm/v0.38.0/install.`  
`sh | bash`

Reinicie o terminal e, para checar se a instalação foi concluída com sucesso, basta utilizar o seguinte comando (retorna a versão do NVM caso tudo esteja ok):

`nvm --version`

Para ver as versões disponíveis do node, execute:
`nvm list-remote`


E por fim, para instalar a versão desejada (14.19.0) execute:
`nvm install v14.19.0`


Para então checar se a instalação do node foi concluída com sucesso, execute: (retorna a versão do node caso tudo tenha ocorrido corretamente)

`node --version`

#### 4.1.2. MongoDB versão 3.4 ou 4.4

Acesse a [documentação do MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) para realizar a instalação de acordo com a sua versão do Ubuntu. Atente-se por instalar essas versões específicas do MongoDB.

Após a instalação do MongoDB e também da inicialização do serviço do banco de dados, você pode acessar o MongoDB digitando:
`mongo`


E então utilizar o seguinte comando para mostrar os _Databases_:
`show dbs`

Para criar um usuário com todas as permissões em todos os databases, utilize o seguinte comando:

`db.createUser({user: "username",pwd: "password",  roles: [ { role: "userAdminAnyDatabase", db: "admin" }, "readWriteAnyDatabase" ]});`

> Nota: Atente-se para substituir o usuário e senha para o nome do usuário e senha que você deseja.

Concluído esta etapa, feche o MongoDB com CTRL+C.

#### 4.1.3. PM2
O PM2 é um gerenciador de processos daemon que facilita a manter o sistema online de maneira bem simples. Para instalar globalmente, vamos utilizar o NPM, já instalado em um passo anterior:

`npm install pm2@latest -g`

Com isso, a instalação do PM2 está concluída e sua utilização será feita apenas após o fim da instalação do Go.Data.

### 4.2. Instalação do Go.Data

Após adquirido o arquivo de instalação do Go.Data e instalado os softwares pré-requisitos, chegamos no passo de instalação do Go.Data. 

Acesse o diretório em que se encontra o Go.Data e então extraia o pacote já baixado no tópico 3 deste documento.

`cd /godata/v2.39.0`

`tar -xpvf go-data-linux-x64 2.39.0.tar.gz`


> **Dica**: após escrever “tar -xpvf ” você pode pressionar a tecla “TAB” do seu teclado para autocompletar o comando com o nome do arquivo que pode ser extraído. Caso haja mais de um arquivo que possa ser extraído pelo “tar -xpvf”, basta pressionar a tecla “TAB” duas vezes que o sistema irá listar o nome dos arquivos que podem ser extraídos.

Caso haja problema de “**Permissão Negada**” (Permission denied) durante a extração, adicione “sudo” antes do último comando, para executar como super usuário:

`sudo tar -xpvf go-data-linux-x64 2.39.0.tar.gz`

Após aguardar a extração do pacote, devemos ter uma estrutura como esta neste diretório: 

![/Instalacao-Go.Data-em-servidor/02.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/Instalacao-Go.Data-em-servidor/02.png "MarineGEO logo")

Agora vamos descobrir o nome do seu usuário para dar as permissões do diretório do Go.Data para este usuário:

`whoami`

Este comando retorna o nome do seu usuário. Você irá utilizar o nome do seu usuário no próximo comando, onde iremos fornecer permissões do diretório do Go.Data para este usuário. Para retornar um diretório, utilize:
`cd ..`

E para conceder as permissões:  
`sudo chown -R seuusuario:seuusuario v2.39.0/`

Substitua o trecho _seuusuario:seuusuario_ pelo nome do seu usuário, como no seguinte exemplo onde o nome do usuário é “fulano”:

`sudo chown -R fulano:fulano v2.39.0/`

Após ter as permissões, vamos entrar no diretório “build” do Go.Data:  
`cd /godata/v2.39.0/go-data/build`

O diretório build contém uma estrutura como esta:
![/Instalacao-Go.Data-em-servidor/03.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/Instalacao-Go.Data-em-servidor/03.png "MarineGEO logo")

Agora vamos executar o seguinte comando com o “npm”:  
`npm install`

Agora aguarde a instalação de outras inúmeras dependências do projeto e, vamos configurar dois arquivos dentro do diretório “server”: o **config.json** e o **datasources.json**. Para isto, irei utilizar o editor de texto “nano”, mas sinta-se livre para utilizar o editor de preferência.

`sudo nano server/config.json`

![/Instalacao-Go.Data-em-servidor/04.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/Instalacao-Go.Data-em-servidor/04.png "MarineGEO logo")

* O arquivo **config.json** tem o formato da Imagem acima , e os atributos que iremos alterar são **host** (1), **protocol**(2) e **port**(3), dentro de “public”.  

* O atributo **host** deve ser preenchido com o seu domínio ou com o seu IP público (endereço), isso depende de como você irá configurar a sua hospedagem. Exemplo de preenchimento: domínio “seudominio.com.br” ou IP “167.49.141.159” (IP aleatório).  

* O atributo **protocol** deve ser preenchido com “http” ou “https”, caso você tenha configurado um certificado de segurança (https) ou não (http).

* O atributo **port** deve ser preenchido com a porta do computador onde você irá rodar o servidor web do Go.Data, por padrão é “3000”.

Realizadas as configurações da aplicação web, vamos acessar as configurações de banco de dados, no arquivo **datasources.json**.

`sudo nano server/datasources.json`


![/Instalacao-Go.Data-em-servidor/05.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/Instalacao-Go.Data-em-servidor/05.png "MarineGEO logo")

O arquivo **datasources.json** tem o formato da Imagem acima, e os atributos que iremos alterar são **port** (1), **database** (2), **password** (3) e **user** (4).  
 
* O atributo **port** deve ser preenchido com a porta do MongoDB configurada em sua máquina, durante a instalação do MongoDB. Por padrão é 27017.  
* O atributo **database** deve ser preenchido com o nome do database que será criado dentro do MongoDB que irá armazenar o banco de dados do Go.Data.  
* O atributo **user** deve ser preenchido com o nome do usuário do banco de dados, configurado na etapa de criação do usuário de banco dados, no tópico 4.1.2 deste documento.  
* O atributo **password** deve ser preenchido com a senha gerada também na configuração do banco de dados, no momento da criação do usuário.

> **Observação**: é extremamente importante manter a sintaxe do arquivo para o funcionamento das configurações, então atente-se às pontuações (vírgula, dois pontos, aspas, etc.).

Após a configuração desses arquivos, vamos inicializar as configurações do banco de dados com o seguinte comando:

`npm run init-database`

Neste momento é necessário aguardar alguns minutos.

> **Observação**: alguns warnings podem surgir ao longo do processo. O motivo desses warnings é o Go.Data utilizar versões antigas de alguns softwares pré-requisitos, mas isso não implica na sua instalação do Go.Data (enquanto não for um erro definitivamente).

Após finalizar a configuração do banco de dados, é só iniciar a aplicação com:
`npm start`

Agora você pode acessar o Go.Data no seu endereço e porta configurado no seu navegador.

![/Instalacao-Go.Data-em-servidor/06.png](/sdsunb/sds-integracoes-hackatona/blob/add-cases-esus/img-docs/Instalacao-Go.Data-em-servidor/06.png "MarineGEO logo")

Para acessar o Go.Data utilize as credenciais:
> ### **E-mail**: _admin@who.int_
> ### **Senha:** _admin_

> **Nota**: Sua senha de administrador deve ser alterada em seu primeiro acesso, ao fazer isso, certifique-se de escolher uma senha com **ao menos 12 caracteres**.

Após realizar essas configurações iniciais, vamos criar um serviço para o Go.Data. Iniciaremos parando o Go.Data no seu terminal com as teclas **CTRL + C**.

De volta ao terminal, vamos utilizar o PM2 (já instalado anteriormente) para o serviço. Basta utilizar o seguinte comando: 

`pm2 start npm --name "app name" -- start`

Onde o “**app name**” dentro das aspas você vai substituir pelo nome do seu serviço, como por exemplo: “go-data” ou “go-data-testes”.

Feito isto e após aguardar alguns segundos, você pode acessar seu endereço e verificar se o Go.Data está funcionando normalmente. 

Para ver os logs você pode utilizar o comando “logs” do PM2 e para ver os processos que estão rodando você pode utilizar o comando “status”:  

`pm2 logs`
`pm2 status`

Acesse a [documentação do PM2](https://pm2.keymetrics.io/docs/usage/pm2-doc-single-page/) para mais informações.

## 5. Conclusão

Agora que você tem o Go.Data instalado em servidor você precisará manter o sistema, ou seja, criar backups, configurar SSL e SMTP (caso não tenha configurado) e realizar configurações iniciais na plataforma (usuários, permissões, idioma, etc.). Para isto, é altamente recomendado a leitura dos manuais encontrados na [comunidade do Go.Data](https://community-godata.who.int/). 