FROM php:7.2.34-fpm

RUN echo "deb http://archive.debian.org/debian buster main contrib non-free" > /etc/apt/sources.list && \
    echo "deb http://archive.debian.org/debian-security buster/updates main contrib non-free" >> /etc/apt/sources.list && \
    echo 'Acquire::Check-Valid-Until "false";' > /etc/apt/apt.conf.d/10no--check-valid-until && \
    apt-get update -yqq

RUN apt-get install -y wget gnupg

# Add APT repositories
RUN bash -c 'curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add -' \
    && bash -c 'echo "deb https://dl.yarnpkg.com/debian/ stable main" > /etc/apt/sources.list.d/yarn.list'

# Update and install dependencies
RUN apt-get install apt-transport-https

RUN apt-get -y install $PHPIZE_DEPS

RUN apt-get update -yqq && \
    apt-get install -yqq \
        bzip2 \
        libbz2-dev \
        git \
        libcurl4-gnutls-dev \
        libpcre3-dev \
        wget \
        mc \
        libzip-dev \
        zlib1g-dev \
        libicu-dev \
        libpng-dev \
        libjpeg-dev \
        libxml2-dev \
        libmagickwand-dev \
        vim \
        htop \
        g++ \
        libxslt1-dev \
        libmemcached-dev

RUN apt-get -y install \
        libnss3 \
        nss-plugin-pem \
        ca-certificates

RUN apt-get -y install locales \
&& printf 'en_US.UTF-8 UTF-8\n' >> /etc/locale.gen \
    && printf 'en_US.UTF-8 UTF-8\n' >> /etc/locale.gen \
    && locale-gen en_US.UTF-8
ENV LANG=en_US.UTF-8

ENV LANGUAGE=en_US:en
ENV LC_NUMERIC=en_US.UTF-8
ENV LC_MONETARY=en_US.UTF-8
ENV LC_ALL=en_US.UTF-8

RUN apt-get install -y libc-client-dev libkrb5-dev && rm -r /var/lib/apt/lists/*
RUN docker-php-ext-configure imap --with-kerberos --with-imap-ssl
RUN docker-php-ext-configure gd --with-jpeg-dir=/usr/include/

# Add PHP extensions
RUN docker-php-ext-install gd pdo_mysql mysqli intl bcmath calendar exif gettext shmop soap sockets sysvmsg sysvsem sysvshm xmlrpc xsl zip opcache
RUN pecl channel-update pecl.php.net && \
    pecl install xdebug igbinary memcached msgpack && \
    docker-php-ext-enable igbinary memcached msgpack

#RUN pecl install xdebug-3.2.0 \
#    && docker-php-ext-enable xdebug

# install php-redis
ENV PHPREDIS_VERSION 5.3.7

RUN curl -L -o /tmp/redis.tar.gz https://github.com/phpredis/phpredis/archive/$PHPREDIS_VERSION.tar.gz  \
    && mkdir /tmp/redis \
    && tar -xf /tmp/redis.tar.gz -C /tmp/redis \
    && rm /tmp/redis.tar.gz \
    && ( \
    cd /tmp/redis/phpredis-$PHPREDIS_VERSION \
    && phpize \
        && ./configure \
    && make -j$(nproc) \
        && make install \
    ) \
    && rm -r /tmp/redis \
    && docker-php-ext-enable redis

#install Imagemagick & PHP Imagick ext
RUN apt-get install -y \
        libmagickwand-dev --no-install-recommends \
        && pecl install imagick && docker-php-ext-enable imagick

# install git
#RUN apt-get install git git-core -y \
#    && apt-get clean \
#    && rm -rf /var/lib/apt/lists/*

#install xdebug
#RUN pecl install xdebug && docker-php-ext-enable xdebug

# remove not necessary files
RUN rm -rf /var/lib/apt/lists/*

# Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

ENV TZ=Europe/Berlin
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone \
    && printf '[PHP]\ndate.timezone = "Europe/Berlin"\n' > /usr/local/etc/php/conf.d/tzone.ini


RUN apt-get update; apt-get install curl gpg -y; 
RUN mkdir -p /etc/apt/keyrings; 
RUN curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
RUN echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_20.x nodistro main" | tee /etc/apt/sources.list.d/nodesource.list
RUN apt-get update && apt-get install -y nodejs
RUN npm install -g bower

RUN apt install wget \
    && export SASS_LIBSASS_PATH=/usr/local/libsass \
    && cd /usr/local \
    && wget -O libsass.zip "https://github.com/sass/libsass/archive/3.6.1.zip" \
    && wget -O sassc.zip "https://github.com/sass/sassc/archive/3.6.1.zip" \
    && unzip libsass.zip \
    && unzip sassc.zip \
    && mv "sassc-3.6.1" sassc \
    && mv "libsass-3.6.1" libsass \
    && cd "/usr/local/sassc" \
    && make \
    && ln -s /usr/local/sassc/bin/sassc /usr/local/bin/sassc \
    && rm -fr /usr/local/*.zip

WORKDIR /home/www/istruct/

RUN usermod -u 1000 www-data

CMD ["php-fpm"]
