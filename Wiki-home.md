## Install Z engine and run sample app

### Prerequisites

This will install required packages in Ubuntu Linux:

``
sudo apt-get install apache2 mysql php7.0 make
``

If you will need to resize images, also instal **gd**:
``
sudo apt-get install php7.0-gd
``

### Get source code

``
cd /var/www
git clone --depth 1 -b <version> --single-branch https://github.com/lotcz/zEngine.git zEngine
``

### Activate sample app

``
cd /var/www/zEngine
make install
``

## Update (within same major version)

``
cd /var/www/zEngine
make update
``

## Upgrade to newer version

``
cd /var/www/zEngine
make upgrade <version>
``