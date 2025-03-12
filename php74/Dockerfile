FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive

# Zmiana domyślnego shella na bash
RUN rm /bin/sh && ln -s /bin/bash /bin/sh

# Dodanie użytkownika www-data do grupy sudo i konfiguracja sudoers
RUN usermod -aG sudo www-data && \
    echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers

# Ustawienie strefy czasowej i konfiguracja PHP
ENV TZ=Europe/Berlin
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
RUN apt-get update && apt-get install -y tzdata && \
    ln -fs /usr/share/zoneinfo/$TZ /etc/localtime && \
    dpkg-reconfigure -f noninteractive tzdata

# Instalacja podstawowych narzędzi, zależności i sprzątanie
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    ansible \
    build-essential \
    ca-certificates \
    software-properties-common \
    xz-utils \
    unzip \
    git \
    wget \
    zlib1g-dev \
    libzip-dev \
    sendmail \
    openssh-client \
    nano \
    locales \
    mc \
    gnupg-agent \
 && rm -rf /var/lib/apt/lists/*

# Dodanie PPA dla PHP i instalacja PHP 7.4 oraz rozszerzeń
RUN add-apt-repository ppa:ondrej/php && apt-get update && \
    apt-get install -y --no-install-recommends \
    php7.4-fpm \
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
    php7.4-sysvshm && rm -rf /var/lib/apt/lists/*

# Konfiguracja locales
RUN printf 'en_US.UTF-8 UTF-8\npl_PL.UTF-8 UTF-8\n' >> /etc/locale.gen && locale-gen
RUN echo "export LANG=en_US.UTF-8" > /root/.bashrc

# Przygotowanie katalogów i ustawienie uprawnień
RUN mkdir -p /run/php /var/lib/php/sessions /app /var/www && \
    chown -R www-data:www-data /run/php /var/lib/php/sessions /app /var/www 

# Aktualizacja PEAR, instalacja Redis i konfiguracja PHP-FPM
RUN pear config-set php_ini /etc/php/7.4/cli/php.ini && \
    pear upgrade --force PEAR && \
    pecl channel-update pecl.php.net && \
    pecl install redis-5.3.7 && \
    echo "extension=redis.so" > /etc/php/7.4/cli/conf.d/20-redis.ini && \
    echo "extension=redis.so" > /etc/php/7.4/fpm/conf.d/20-redis.ini && \
    sed -i 's/listen = .*/listen = 9000/' /etc/php/7.4/fpm/pool.d/www.conf

# Instalacja Composera
RUN wget -O composer-setup.php https://getcomposer.org/installer && \
    php composer-setup.php --install-dir=/usr/local/bin --filename=composer && \
    rm composer-setup.php

# Instalacja NVM, Node.js i npm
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

# Weryfikacja instalacji
RUN node -v && npm -v && composer -V

# Ustawienie katalogu roboczego i zmiana UID dla www-data
WORKDIR /home/www/istruct/current/
RUN usermod -u 1000 www-data

# Uruchomienie PHP-FPM
CMD ["php-fpm7.4", "-F"]
