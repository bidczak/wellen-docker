FROM php:8.1-fpm
WORKDIR /home/www/istruct/current/

RUN apt-get update -yqq && apt-get install -my wget gnupg

# Add www-data to sudoers
RUN usermod -aG sudo www-data
RUN echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers
RUN usermod -u 1000 www-data

# Add APT repositories
RUN bash -c 'curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add -' \
    && bash -c 'echo "deb https://dl.yarnpkg.com/debian/ stable main" > /etc/apt/sources.list.d/yarn.list' \

# Install necessary packages including ICU, PNG, XML, CURL, and XSLT libraries
RUN apt-get update -yqq && apt-get install -y \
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
    zlib1g-dev \
    libzip-dev \
    sendmail \
    sassc \
    openssh-client \
    nano \
    libicu-dev \
    libpng-dev \
    libxml2-dev \
    g++ \
    libcurl4-openssl-dev \
    libxslt1-dev \
    libedit-dev
RUN ln -s /usr/bin/sassc /usr/local/bin/sassc

# Install PHP extensions
RUN docker-php-ext-configure intl \
    && docker-php-ext-install intl \
    opcache \
    pdo_mysql \
    gd \
    zip \
    xml \
    curl \
    bcmath \
    soap \
    xsl \
    mysqli \
    calendar \
    gettext

RUN pecl install xdebug \
    && docker-php-ext-enable xdebug

# Install PHP Redis extension
RUN pecl install redis \
    && docker-php-ext-enable redis

#install Imagemagick & PHP Imagick ext
RUN apt-get install -y \
        libmagickwand-dev --no-install-recommends \
        && pecl install imagick && docker-php-ext-enable imagick

RUN apt-get -y install locales \
&& printf 'en_US.UTF-8 UTF-8\n' >> /etc/locale.gen \
    && printf 'pl_PL.UTF-8 UTF-8\n' >> /etc/locale.gen \
    && locale-gen \
    && export LANG=en_US.UTF-8

ENV TZ=Europe/Berlin
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone \
    && printf '[PHP]\ndate.timezone = "Europe/Berlin"\n' > /usr/local/etc/php/conf.d/tzone.ini

# Install Composer
RUN wget -O composer-setup.php https://getcomposer.org/installer
RUN php composer-setup.php --install-dir=/usr/local/bin --filename=composer

# Install Node Version Manager (NVM) and Node.js
RUN mkdir -p /usr/local/nvm
ENV NVM_DIR /usr/local/nvm
ENV NODE_VERSION 15.6.0

RUN curl --silent -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.2/install.sh | bash

# Install Node.js and npm using bash
RUN bash -c "source $NVM_DIR/nvm.sh \
    && nvm install $NODE_VERSION \
    && nvm alias default $NODE_VERSION \
    && nvm use default"

# Add Node.js and npm to PATH
ENV NODE_PATH $NVM_DIR/v$NODE_VERSION/lib/node_modules
ENV PATH $NVM_DIR/versions/node/v$NODE_VERSION/bin:$PATH

# Create the /var/www directory and set permissions
RUN mkdir -p /var/www && chown -R www-data:www-data /var/www

# Confirm installation
RUN npm install --global bower@1.8.4
RUN node -v
RUN npm -v
RUN bower -version
RUN composer -V