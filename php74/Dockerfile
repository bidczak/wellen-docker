FROM ubuntu:22.04
RUN rm /bin/sh && ln -s /bin/bash /bin/sh

RUN usermod -aG sudo www-data
RUN echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers

RUN apt-get update && apt-get install -y \
    curl \
    ansible \
    build-essential \
    ca-certificates \
    software-properties-common \
    xz-utils \
    unzip \
    git \
    wget \
    software-properties-common \
    zlib1g-dev  \
    libzip-dev  \
    sendmail \
    sassc \
    openssh-client \
    nano
RUN ln -s /usr/bin/sassc /usr/local/bin/sassc

RUN add-apt-repository ppa:ondrej/php
RUN apt-get update

# Create the directory for PHP-FPM socket
RUN mkdir -p /run/php && chown -R www-data:www-data /run/php

# Install PHP 7.4 and PHP-FPM with additional extensions
RUN apt -y install php7.4-fpm \
    php7.4-mbstring \
    php7.4-zip  \
    php7.4-xml \
    php7.4-curl \
    php7.4-gd \
    php7.4-mysql \
    php-pear \
    php7.4-dev \
    php7.4-cli \
    php7.4-bcmath \
    php7.4-intl \
    php7.4-soap \
    php7.4-xmlrpc \
    php7.4-xsl \
    php7.4-json \
    php7.4-opcache \
    php7.4-readline \
    php7.4-pdo \
    php7.4-pdo-mysql \
    php7.4-mysqli \
    php7.4-calendar \
    php7.4-exif \
    php7.4-gettext \
    php7.4-shmop \
    php7.4-sockets \
    php7.4-sysvmsg \
    php7.4-sysvsem \
    php7.4-sysvshm

# Install build dependencies
RUN apt-get install -y build-essential

# Update PEAR and reconfigure
RUN pear config-set php_ini /etc/php/7.4/cli/php.ini \
    && pear upgrade --force PEAR \
    && pecl channel-update pecl.php.net

# Install and enable Redis extension
RUN pecl install redis-5.3.7 \
    && echo "extension=redis.so" > /etc/php/7.4/cli/conf.d/20-redis.ini \
    && echo "extension=redis.so" > /etc/php/7.4/fpm/conf.d/20-redis.ini

# Configure PHP-FPM to listen on port 9000
RUN sed -i 's/listen = .*/listen = 9000/' /etc/php/7.4/fpm/pool.d/www.conf

# Ensure session save path is writable
RUN mkdir -p /var/lib/php/sessions && chown -R www-data:www-data /var/lib/php/sessions

RUN rm -rf /var/lib/apt/lists/*
RUN mkdir /app
RUN chown -R www-data:www-data /app

RUN apt-get -y install locales \
&& printf 'en_GB.UTF-8 UTF-8\n' >> /etc/locale.gen \
    && printf 'pl_PL.UTF-8 UTF-8\n' >> /etc/locale.gen \
    && locale-gen

RUN wget -O composer-setup.php https://getcomposer.org/installer
RUN php composer-setup.php --install-dir=/usr/local/bin --filename=composer
RUN mkdir -p /usr/local/nvm
ENV NVM_DIR /usr/local/nvm
ENV NODE_VERSION 15.6.0

RUN curl --silent -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.2/install.sh | bash

# install node and npm
RUN source $NVM_DIR/nvm.sh \
    && nvm install $NODE_VERSION \
    && nvm alias default $NODE_VERSION \
    && nvm use default

# add node and npm to path so the commands are available
ENV NODE_PATH $NVM_DIR/v$NODE_VERSION/lib/node_modules
ENV PATH $NVM_DIR/versions/node/v$NODE_VERSION/bin:$PATH

ENV TZ=Europe/Berlin
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone \
    && printf '[PHP]\ndate.timezone = "Europe/Berlin"\n' > /usr/local/etc/php/conf.d/tzone.ini

# Create the /var/www directory and set permissions
RUN mkdir -p /var/www && chown -R www-data:www-data /var/www

# Confirm installation
#RUN npm install --global bower@1.8.4
RUN node -v
RUN npm -v
#RUN bower -version
RUN composer -V

WORKDIR /home/www/istruct/current/

RUN usermod -u 1000 www-data

# Ensure PHP-FPM is started
CMD ["php-fpm7.4", "-F"]