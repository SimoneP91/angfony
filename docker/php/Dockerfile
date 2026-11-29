# Immagine PHP per Angfony: PHP 8.4 con FPM, più le estensioni e gli strumenti
# che servono a Symfony. Symfony 8 richiede PHP 8.4 o superiore.
#
# "fpm" = FastCGI Process Manager: PHP che resta acceso in attesa di richieste
# (da nginx), invece di partire ogni volta come lo script lanciato da terminale.
# "alpine" = basata su Alpine Linux, una distribuzione piccolissima.
FROM php:8.4-fpm-alpine

# Programmi di sistema che servono a composer per scaricare i pacchetti.
# --no-cache = non lascia nell'immagine l'elenco dei pacchetti scaricato.
RUN apk add --no-cache git unzip

# install-php-extensions: uno script molto usato che installa le estensioni PHP
# insieme alle librerie di sistema di cui hanno bisogno, senza doverle elencare a mano.
# COPY --from=immagine prende un file da un'altra immagine, senza installarla.
COPY --from=mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/

# Le estensioni:
# - pdo_mysql: per parlare con MySQL (la usa Doctrine);
# - intl: lingue, date e numeri localizzati (la usano diversi componenti di Symfony);
# - opcache: tiene in memoria il PHP già compilato, così le pagine sono più veloci;
# - zip: per composer, che scarica i pacchetti come archivi zip.
RUN install-php-extensions pdo_mysql intl opcache zip

# Composer, il gestore dei pacchetti PHP, copiato dall'immagine ufficiale di composer.
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

# Le nostre impostazioni di PHP (fuso orario, memoria…).
COPY php.ini /usr/local/etc/php/conf.d/angfony.ini

# La cartella dove i comandi partono quando entri nel container.
WORKDIR /var/www/backend
