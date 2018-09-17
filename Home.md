## Install

### Prerequisites

This will install required packages in Ubuntu Linux:

    sudo apt-get install git apache2 mysql php7.0 libapache2-mod-php make

If you will need to resize images, then also install **gd**:

    sudo apt-get install php7.0-gd

Enable **mod_rewrite** in Apache:

    a2enmod rewrite

### Get source code

    cd /var/www
    git clone --depth 1 -b <version> --single-branch https://github.com/lotcz/zEngine.git zEngine

Now **zEngine** is ready for use. Try [sample app](https://github.com/lotcz/zSample) to see it in action.

## Update

Update within same major version:

    cd /var/www/zEngine
    make update

## Upgrade

Upgrade to newer major version:

    cd /var/www/zEngine
    make upgrade <version>
