# imagem base
FROM php:8.5.13-fpm-alpine # [OPCIONAL] Altere somente se quiser atualizar ou trocar a versão do PHP.

# instalação de dependências e extensões
RUN apk update && apk add --no-cache \
    libpng-dev \
    libjpeg-turbo-dev \
    freetype-dev \
    libzip-dev \
    git \
    unzip \
    icu-dev \
    libxml2-dev \
    openssl-dev \
    bash \
    --virtual .build-deps gcc g++ make

# instalar extensão PDO MySQL
RUN docker-php-ext-install gd pdo pdo_mysql

# instalar o NodeJS e NPM
RUN apk add nodejs npm

# adicionar o composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
