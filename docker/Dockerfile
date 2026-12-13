FROM php:8.4-apache-trixie

RUN echo "ServerName localhost" >> /etc/apache2/apache2.conf \
  \
  &&  apt-get update \
  &&  apt-get install -y --no-install-recommends \
  locales apt-utils git libicu-dev g++ libpng-dev libjpeg62-turbo-dev libxml2-dev libzip-dev libonig-dev libxslt-dev unzip nodejs npm wget \
  \
  &&  echo "en_US.UTF-8 UTF-8" > /etc/locale.gen  \
  &&  echo "fr_FR.UTF-8 UTF-8" >> /etc/locale.gen \
  &&  locale-gen \
  \
  &&  curl -sS https://getcomposer.org/installer | php -- \
  &&  mv composer.phar /usr/local/bin/composer \
  \
  &&  curl -sS https://get.symfony.com/cli/installer | bash \
  &&  mv "$(ls /root/.config/symfony-cli/bin/symfony /root/.symfony5/bin/symfony 2>/dev/null | head -n1)" /usr/local/bin/symfony \
  \
  &&  docker-php-ext-configure \
  intl \
  &&  docker-php-ext-configure gd --with-jpeg \
  &&  docker-php-ext-install \
  pdo pdo_mysql opcache intl zip calendar dom mbstring gd xsl \
  \
  &&  pecl install apcu && docker-php-ext-enable apcu

COPY uploads.ini /usr/local/etc/php/conf.d/uploads.ini

WORKDIR /var/www/