# Documentação e dados do Go.Data no servidor do GDF

## 1. Propósito
> Este documento tem como objetivo documentar a instalação do Go.Data no servidor do GDF para futuras consultas para manutenção e/ou atualização. Este documento contém dados sensíveis acerca da máquina, não compartilhe com quem não tem autorização.

## 2. Máquina
> O Go.Data foi instalado na infraestrutura do GDF, com acesso via VPN disponibilizado. As especificações da máquina são:
* > Ubuntu Bionic 18.04
* > 100GB de HD
* > 16GB de Memória RAM
* > 4 CPU Intel(R) Xeon(R) CPU E7-8870 2.40GHz

## 3. Programas instalados
> Durante o processo de instalação do Go.Data, alguns softwares pré-requisitos foram instalados:
* > NVM - Node Version Manager
* > Node v8.17.0
* > Pacote Build Essential
* > MongoDB 4.4.6
* > PM2 (via NPM, globalmente) - o PM2 é um gerenciador de processos daemon que facilita a manter o sistema online de maneira bem simples.
* > Go.Data v2.37.0
* > Authbind - Permite que usuários não-root rode programas em portas inferiores a 1024

## 4. Serviços
> Para o funcionamento do sistema, alguns serviços estão rodando na máquina, e estes são:
### 4.1 MongoDB - via **systemctl**
* Há um arquivo mongo.service em /etc/systemd/system/ utilizado para iniciar/parar o serviço do MongoDB

### 4.2 Go.Data - via **PM2**
* O Go.Data está configurado com o authbind.
* O Go.Data foi executado pelo PM2 pelo seguinte comando dentro do diretório /godata/v2.37.0/go-data/build: 

`pm2 start npm --name "go-data-gdf" -- start`

* Desta forma, o Go.Data foi executado como um serviço node. Para listar os serviços, basta executar (note que o nome do serviço é “go-data-gdf”):

`pm2 list`

* Para mais informações, acesse a [documentação do PM2](https://pm2.keymetrics.io/docs/usage/quick-start/).


## 5. Go.Data
> O Go.Data foi instalado no diretório /godata. Dentro deste diretório, há um diretório com a versão atual do Go.Data (v2.37.0). A ideia é criar um diretório para cada versão do Go.Data instalada. 
> O nome do database que contém o Go.Data é:

`go-data-gdf`

Segue os principais arquivos para configuração básica do sistema:

* README - /godata/v2.37.0/go-data/build
* config.json - /godata/v2.37.0/go-data/build/server
* datasources.json - /godata/v2.37.0/go-data/build/server

No **config.json** é possível configurar domínio, tempo de expiração do token, mapas padrões e muitos outros recursos.
No **datasources.json** é possível configurar banco de dados e SMTP. 
Para mais informações sobre o preenchimento destes arquivos, consulte os manuais “_Go.Data IT Admin Guide_” e “_Go.Data Implementation Guide_” [na comunidade do Go.Data.](https://community-godata.who.int/)







