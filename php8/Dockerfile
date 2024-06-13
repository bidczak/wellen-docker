FROM php:8.3.8-fpm
WORKDIR /app

RUN apt-get update -yqq \
    && apt-get install -my wget

RUN apt-get install -y zlib1g-dev libicu-dev g++ \
      && docker-php-ext-configure intl \
      && docker-php-ext-install intl opcache pdo_mysql

RUN pecl install xdebug \
    && docker-php-ext-enable xdebug

# composer & symfony
COPY --from=composer:latest /usr/bin/composer /usr/local/bin/composer
ENV COMPOSER_ALLOW_SUPERUSER=1
RUN wget https://get.symfony.com/cli/installer -O - | bash \
    && mv /root/.symfony5/bin/symfony /usr/local/bin/symfony \
    && symfony check:requirements

