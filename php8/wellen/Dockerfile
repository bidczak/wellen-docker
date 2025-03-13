FROM php:8.1-fpm
WORKDIR /home/www/istruct/current/

ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Europe/Berlin

# Aktualizacja i instalacja podstawowych pakietów (scalone)
RUN apt-get update -yqq && \
    apt-get install -y \
      wget \
      gnupg \
      curl \
      ansible \
      build-essential \
      ca-certificates \
      software-properties-common \
      xz-utils \
      unzip \
      git \
      zlib1g-dev \
      libzip-dev \
      sendmail \
      openssh-client \
      nano \
      libicu-dev \
      libpng-dev \
      libxml2-dev \
      g++ \
      libcurl4-openssl-dev \
      libxslt1-dev \
      libedit-dev \
      locales \
      mc && \
    rm -rf /var/lib/apt/lists/*

# Konfiguracja lokalizacji
RUN printf 'en_US.UTF-8 UTF-8\npl_PL.UTF-8 UTF-8\n' >> /etc/locale.gen && \
    locale-gen && \
    export LANG=en_US.UTF-8

# Ustawienie strefy czasowej
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && \
    echo $TZ > /etc/timezone && \
    printf '[PHP]\ndate.timezone = "Europe/Berlin"\n' > /usr/local/etc/php/conf.d/tzone.ini

# Dodanie repozytorium Yarn
RUN curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add - && \
    echo "deb https://dl.yarnpkg.com/debian/ stable main" > /etc/apt/sources.list.d/yarn.list

# Modyfikacja użytkownika www-data
RUN usermod -aG sudo www-data && \
    echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers && \
    usermod -u 1000 www-data

# Instalacja PHP rozszerzeń
RUN docker-php-ext-configure intl && \
    docker-php-ext-install \
      intl \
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

# Instalacja Xdebug
RUN pecl install xdebug && docker-php-ext-enable xdebug

# install Imagemagick & PHP Imagick ext
RUN apt-get update && apt-get install -y libmagickwand-dev --no-install-recommends && rm -rf /var/lib/apt/lists/* \
      && mkdir -p /usr/src/php/ext/imagick \
      && chmod 777 /usr/src/php/ext/imagick \
      && curl -fsSL https://github.com/Imagick/imagick/archive/refs/tags/3.7.0.tar.gz | tar xvz -C "/usr/src/php/ext/imagick" --strip 1 \
      && docker-php-ext-install imagick \
      && rm /etc/ImageMagick-6/policy.xml

RUN apt-get -y install locales \
&& printf 'en_US.UTF-8 UTF-8\n' >> /etc/locale.gen \
    && printf 'pl_PL.UTF-8 UTF-8\n' >> /etc/locale.gen \
    && locale-gen \
    && export LANG=en_US.UTF-8

# Instalacja Redis
RUN pecl install redis && docker-php-ext-enable redis

# Instalacja Composer
RUN wget -O composer-setup.php https://getcomposer.org/installer && \
    php composer-setup.php --install-dir=/usr/local/bin --filename=composer && \
    rm composer-setup.php

# Instalacja NVM i Node.js (zachowując ustawienie zmiennych środowiskowych)
ENV NVM_DIR=/usr/local/nvm
ENV NODE_VERSION=22.14.0
RUN mkdir -p $NVM_DIR && \
    curl --silent -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash && \
    . $NVM_DIR/nvm.sh && \
    nvm install $NODE_VERSION && \
    nvm alias default $NODE_VERSION && \
    nvm use default
ENV NODE_PATH=$NVM_DIR/versions/node/v$NODE_VERSION/lib/node_modules
ENV PATH=$NVM_DIR/versions/node/v$NODE_VERSION/bin:$PATH

# Tworzenie katalogu dla aplikacji i ustawienie uprawnień
RUN mkdir -p /var/www && chown -R www-data:www-data /var/www
RUN usermod -u 1000 www-data
RUN usermod -s /bin/bash www-data

# Potwierdzenie instalacji
RUN node -v && npm -v && composer -V
