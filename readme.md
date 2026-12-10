# PHP Docker Template

Ambiente de desenvolvimento PHP utilizando Docker, com PHP-FPM, Nginx e MySQL. Desenvolvido para facilitar a criação e configuração de ambientes locais, permitindo trabalhar com diferentes projetos PHP sem precisar instalar PHP, Nginx ou MySQL diretamente no sistema operacional.

O template pode ser utilizado tanto em projetos com frameworks, como Laravel, quanto em aplicações desenvolvidas em PHP puro.

## Tecnologias

- **PHP 8.5** – Linguagem principal e execução através do PHP-FPM.
- **Nginx** – Servidor web responsável por receber as requisições HTTP e encaminhá-las ao PHP-FPM.
- **MySQL 9.7** – Sistema de gerenciamento de banco de dados.
- **Docker** – Containerização dos serviços.
- **Docker Compose** – Orquestração e gerenciamento dos containers.
- **Composer** – Gerenciamento de dependências PHP.
- **Node.js e npm** – Disponíveis no container PHP para ferramentas de desenvolvimento frontend.

## Estrutura do projeto

```text
php-docker-template/
│
├── docker/
│   ├── nginx/
│   │   └── default.conf
│   │
│   └── php/
│       └── Dockerfile
│
├── project/
│   └── public/
│       └── index.php
│
├── docker-compose.yml
└── README.md
```

### Diretórios

| Diretório/arquivo | Responsabilidade |
|---|---|
| `docker/php/` | Configuração e construção da imagem PHP. |
| `docker/nginx/` | Configuração do servidor Nginx. |
| `project/` | Código-fonte da aplicação. |
| `docker-compose.yml` | Definição e orquestração dos serviços. |

A pasta `project/` é compartilhada entre os containers PHP e Nginx, permitindo que ambos acessem os mesmos arquivos da aplicação.

## Pré-requisitos

Antes de utilizar o ambiente, é necessário ter instalado:

- Docker Engine.
- Docker Compose (plugin `docker compose`).
- Git.

Não é necessário instalar PHP, Composer, MySQL ou Nginx diretamente no sistema operacional, desde que as ferramentas necessárias estejam disponíveis na imagem PHP.

## Instalação

### 1. Clonar o repositório

```bash
git clone https://github.com/SEU_USUARIO/php-docker-template.git
```

Entre no diretório:

```bash
cd php-docker-template
```

### 2. Configurar o projeto

Os arquivos da aplicação devem ficar dentro da pasta `project/`.

Para uma aplicação PHP simples, você pode começar criando:

```text
project/
└── public/
    └── index.php
```

Exemplo de `index.php`:

```php
<?php

echo "Ambiente PHP funcionando!";
```

### 3. Configurar o Docker Compose

Antes de iniciar, confira o arquivo `docker-compose.yml`.

Personalize os seguintes valores:

- `container_name`: nome exclusivo dos containers.
- `MYSQL_DATABASE`: nome do banco de dados.
- `MYSQL_USER`: usuário do banco.
- `MYSQL_PASSWORD`: senha do usuário.
- `MYSQL_ROOT_PASSWORD`: senha do usuário root.
- Portas: altere quando houver conflito com outros projetos.
- Nome da rede: utilize um nome exclusivo para cada projeto.

A imagem PHP é construída a partir do Dockerfile localizado em `docker/php/`.

### 4. Configurar o Nginx

O arquivo `docker/nginx/default.conf` define as configurações do servidor.

O diretório público da aplicação é:

```nginx
root /var/www/html/public;
```

O Nginx encaminha as requisições PHP para o serviço PHP-FPM:

```nginx
fastcgi_pass php:9000;
```

O endereço `php` corresponde ao nome do serviço definido no Docker Compose.

### 5. Construir e iniciar os containers

```bash
docker compose up -d --build
```

O Docker irá construir a imagem PHP, baixar as imagens necessárias e iniciar os serviços.

Para verificar os containers:

```bash
docker compose ps
```

A aplicação estará disponível em:

```text
http://localhost
```

## Comandos úteis

### Gerenciamento dos containers

Iniciar os serviços:

```bash
docker compose up -d
```

Construir novamente as imagens e iniciar:

```bash
docker compose up -d --build
```

Parar os serviços sem remover os containers:

```bash
docker compose stop
```

Iniciar serviços que foram parados:

```bash
docker compose start
```

Parar e remover os containers e a rede do projeto:

```bash
docker compose down
```

**Atenção:** o comando `docker compose down` não remove os volumes nomeados por padrão. Portanto, os dados do MySQL permanecem armazenados.

Para remover também os volumes:

```bash
docker compose down -v
```

**Cuidado:** esse último comando apaga os dados persistidos no volume do banco de dados.

### Acessar o container PHP

Abrir um terminal dentro do container:

```bash
docker compose exec php sh
```

Verificar a versão do PHP:

```bash
docker compose exec php php -v
```

Verificar a versão do Composer:

```bash
docker compose exec php composer --version
```

Instalar dependências:

```bash
docker compose exec php composer install
```

### Acessar o MySQL

Abrir o terminal do MySQL:

```bash
docker compose exec mysql mysql -u root -p
```

Também é possível acessar o banco através de ferramentas gráficas, como DBeaver e MySQL Workbench.

Para conexões realizadas pelo próprio computador, utilize:

- Host: `127.0.0.1`
- Porta: `3306` (ou a porta configurada no lado esquerdo do mapeamento).
- Usuário: definido em `MYSQL_USER`.
- Senha: definida em `MYSQL_PASSWORD`.

Para conexões entre containers, utilize:

- Host: `mysql`
- Porta: `3306`.

## Utilizando com diferentes projetos PHP

Uma das principais vantagens deste template é a possibilidade de reutilização.

Você pode clonar o repositório para cada novo projeto e manter ambientes independentes.

Exemplos:

```text
projetos/
│
├── projeto-laravel/
│   ├── docker-compose.yml
│   └── project/
│
├── projeto-php-puro/
│   ├── docker-compose.yml
│   └── project/
│
└── outro-projeto/
    ├── docker-compose.yml
    └── project/
```

Cada projeto terá seus próprios containers, rede e volume de banco de dados.

### Executando vários projetos simultaneamente

Para executar mais de um projeto ao mesmo tempo, alguns cuidados são necessários:

| Configuração | Recomendação |
|---|---|
| Nome do serviço | Pode ser repetido em redes independentes. |
| Nome do container | Deve ser exclusivo no Docker. |
| Nome da rede | Pode ser exclusivo por projeto. |
| Nome do volume | Deve ser exclusivo para separar os bancos de dados. |
| Portas externas | Não podem entrar em conflito. |
| Imagem PHP | Pode ser compartilhada entre projetos compatíveis. |

Por exemplo, se dois projetos utilizarem a porta 80, será necessário alterar o mapeamento de um deles:

```yaml
ports:
  - "8080:80"
```

Nesse caso, o segundo projeto estará disponível em `http://localhost:8080`.

O mesmo princípio vale para a porta externa do MySQL e para a porta do Vite.

## Persistência dos dados

O MySQL utiliza um volume Docker para armazenar seus dados:

```yaml
volumes:
  - mysql_data:/var/lib/mysql
```

Isso significa que os dados do banco não são perdidos quando os containers são removidos com `docker compose down`.

O volume permanece disponível mesmo após a recriação dos containers.

Cada projeto deve utilizar um nome de volume exclusivo para evitar compartilhar acidentalmente os mesmos dados.

**Importante:** as variáveis `MYSQL_DATABASE`, `MYSQL_USER` e `MYSQL_PASSWORD` são utilizadas na inicialização de um diretório de dados vazio. Alterar essas variáveis posteriormente não modifica automaticamente usuários, senhas ou bancos já existentes.

## Segurança

Este ambiente foi desenvolvido para desenvolvimento local.

Antes de utilizar qualquer configuração em produção:

- Utilize senhas fortes e não compartilhe credenciais.
- Não publique arquivos `.env` com informações sensíveis.
- Não exponha desnecessariamente as portas do banco de dados.
- Configure corretamente as permissões dos arquivos.
- Utilize HTTPS e configurações adequadas para o servidor de produção.

Não utilize as credenciais de exemplo deste template em ambientes públicos ou de produção.

## Objetivo

Este projeto surgiu da necessidade de manter um ambiente de desenvolvimento PHP organizado, reutilizável e independente das instalações locais do sistema operacional.

A proposta é simplificar a criação de novos projetos, facilitar o gerenciamento dos serviços e permitir que diferentes aplicações PHP utilizem uma infraestrutura semelhante.

## Licença

Este projeto está disponível sob a licença MIT.

Você pode utilizar, modificar e adaptar o template para seus próprios projetos.