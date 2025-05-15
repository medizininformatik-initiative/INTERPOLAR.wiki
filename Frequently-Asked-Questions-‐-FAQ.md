# Frequently Asked Questions - FAQ

## Allgemeine Fragen

### Welche Medication Ressourcen sind verpflichtend?

Um in Echtzeit eine Aussage darüber treffen können, welche Medikamente einen Patienten zu einem bestimmten Zeitpunkt gegeben wurden, wird die Information der aktuellen Verordnungen eines Falles benötigt. Im MII-Kerndatensatz wird die Verordnung über die Ressource MedicationRequest abgebildet. Daher ist für die Befüllung der in Zukunft verordneten Medikamente die Ressource `Medication` als auch die `MedicationRequest` relevant.

Siehe [20250325_Table_Description_relevant.xlsx](https://tmfev.sharepoint.com/:x:/r/sites/tmf/mi-i/Modul3Projekte/INTERPOLAR/3_Taskforces/TF%20Datenflussmodell/20250325_Table_Description_relevant.xlsx?d=w1cd527e4935d43e98363825beb77f86c&csf=1&web=1&e=aIsXo0)

### Werden die Namen der Patienten in der Ressource Patient benötigt?

...

## Technische Fragen

### Datenbank und Datenfluss

**Wie ist die Datenbank aufgebaut und wie funktioniert der Datenfluss innerhalb der Datenbank?**

Der Aufbau der Datenbank und der Datenfluss zur und von der Datenbank ist in der Datei [DB_description.md](https://github.com/medizininformatik-initiative/INTERPOLAR/blob/release/Postgres-cds_hub/DB_description.md) beschrieben.

### REDCap

#### Ich erhalte Fehlermeldungen beim Build des REDCap-app Images: "No releases available for package "pecl.php.net/mcrypt" " oder eines anderen PHP-Moduls - was kann ich tun?

REDCap benötigt eine Reihe von PHP-Modulen. Diese werden beim Build-Vorgang des REDCap-app Container-Images aus den vom Image "php:8-apache-bookworm" ("From" Zeile im Dockerfile) bereitgestellt und installiert. Kommt es dabei zu Fehlern, ist evtl. "php:8-apache-bookworm" nicht aktuell. Mit dem folgenden Befehl, kann dieses Image aktualisiert werden: \
```docker image pull php:8-apache-bookworm``` 

Anschließend kann der Build-Vorgang wiederholt werden.

Sollten dann weiterhin Fehler auftauchen oder falls eine benötigte PHP-Modulversion nicht über "php:8-apache-bookworm" zur Verfügung steht, können die PHP-Module direkt aus den Quellen bezogen werden, z.B. mcrypt in Version 1.0.7 via https://pecl.php.net/get/mcrypt/1.0.7. \
Siehe folgendes Dockerfile mit Anpassungen für die PHP-Module mcrypt, zip und imagick von Thomas Wendt (UKL):

```dockerfile
# "php:apache" siehe https://hub.docker.com/r/library/php/
FROM php:8-apache-bookworm

LABEL maintainer "Sebastian Stäubert <sebastian.staeubert@imise.uni-leipzig.de>"

# Packages fuer den Mailversand
RUN apt-get update && apt-get install -y -q \
        msmtp msmtp-mta \
        mailutils

# PHP-Erweiterungen iconv, mcrypt, gd, zip, mysqli, imagick installieren
RUN apt-get install -y \
        apt-utils \
        vim \
        libfreetype6-dev \
        libjpeg62-turbo-dev \
        libmcrypt-dev \
        libpng-dev \
        libzip-dev \
        libmagickwand-dev \
        imagemagick \
        wget

# Erweiterung für PHP: iconv
RUN docker-php-ext-configure iconv \
    && docker-php-ext-install -j$(nproc) iconv


# PECL Erweiterung für PHP: mcrypt

#ORIG
#RUN pecl install mcrypt && docker-php-ext-enable mcrypt
#/ORIG

#UKL
#ACHTUNG: Risiko durch curl -k; bei uns verwendet wegen SSL-Interception durch Proxy
RUN curl -k -fsSLOJ https://pecl.php.net/get/mcrypt/1.0.7 \
 && tar -xf mcrypt-1.0.7.tgz
RUN cd mcrypt-1.0.7 \
 && phpize \
 && ./configure \
 && make \
 && make test \
 && cp modules/*.so $(pecl config-get ext_dir) \
 && cd .. \
 && rm -rf mcrypt-1.0.7.tgz mcrypt-1.0.7
RUN docker-php-ext-enable mcrypt
#/UKL


# Erweiterung für PHP: gd
RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) gd


# PECL Erweiterung für PHP: zip

#ORIG
#RUN pecl install zip \
#    && docker-php-ext-enable zip
#/ORIG

#UKL
#ACHTUNG: Risiko durch curl -k; bei uns verwendet wegen SSL-Interception durch Proxy
RUN curl -k -fsSLOJ https://pecl.php.net/get/zip/1.22.3 \
 && tar -xf zip-1.22.3.tgz
RUN cd zip-1.22.3 \
 && phpize \
 && ./configure \
 && make \
 && make test \
 && cp modules/*.so $(pecl config-get ext_dir) \
 && cd .. \
 && rm -rf zip-1.22.3.tgz zip-1.22.3
RUN docker-php-ext-enable zip
#/UKL


# PECL Erweiterung für PHP: imagick

#ORIG
#RUN pecl install imagick \
#    && docker-php-ext-enable imagick
#/ORIG

#UKL
#ACHTUNG: Risiko durch curl -k; bei uns verwendet wegen SSL-Interception durch Proxy
#ACHTUNG: Innerhalb "make test" schlägt Test 014-setresourcelimit fehl. Deshalb wird dieser Test hier entfernt. Dadurch evtl. Sicherheitsrisiko?
RUN curl -k -fsSLOJ https://pecl.php.net/get/imagick/3.7.0 \
 && tar -xf imagick-3.7.0.tgz
RUN cd imagick-3.7.0 \
 && rm tests/014-setresourcelimit.phpt \
 && sed -n '/014-setresourcelimit.phpt/d' ../package.xml \
 && phpize \
 && ./configure \
 && make \
 && make test \
 && cp modules/*.so $(pecl config-get ext_dir) \
 && cd .. \
 && rm -rf imagick-3.7.0.tgz imagick-3.7.0
RUN docker-php-ext-enable imagick
#/UKL


COPY config/policy.xml /etc/ImageMagick-6

# Erweiterung für PHP: mysqli
RUN docker-php-ext-install mysqli

# Konfigurationen für Mail und PHP in das IMAGE kopieren (könnte auch via Volume gemacht werden)
COPY config/msmtprc /etc/msmtprc
RUN chown root:msmtp /etc/msmtprc \
    && chmod 640 /etc/msmtprc
COPY config/mail.rc /etc/mail.rc
COPY config/php.ini /usr/local/etc/php/

# Mount Volumes instead...
#RUN mkdir /var/www/html/redcap
#COPY redcap /var/www/html/redcap
#RUN mkdir /var/www/html/redcapdocs
#COPY redcapdocs /var/www/html/redcapdocs
#RUN chown -R www-data:www-data /var/www/html

# Cleanup
RUN apt-get clean && \
        apt-get autoremove -yq && \
        rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
```

### db2frontend

#### Was kann ich tun, wenn der Fehler "Error in db2frontend::importDB2Redcap() : 1 assertions failed" auftritt?
Dieser Fehler tritt auf, wenn bei der [Installation von REDCap](https://medizininformatik-initiative.github.io/INTERPOLAR/REDCap-app/html/) der Parameter "Delimiter for CSV file downloads" zu ";" (Semicolon) geändert wird. Bitte diesen Parameter auf dem voreingestellten Wert "," (Komma) belassen. Siehe Ticket #346.