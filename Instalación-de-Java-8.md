Debian Jessie viene con Java 7, para esta app necesitamos la última versión 8.

# Instalar Java 8

Para instalar Java 8 existen dos opciones:

## Instalar el binario de Oracle

...

## Instalar OpenJDK 8

OpenJDK es una versión libre del Java Development Kit, es la que viene por defecto instalada en la versión 7.

Debian tiene un paquete [OpenJDK 8](https://packages.debian.org/es/sid/openjdk-8-jdk), que en teoría podríamos instalar simplemente con el administrador de paquetes *aptitude* o similar.

Sin embargo, este paquete tiene actualmente un [bug](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=851667), debido a que su dependencia *ca-certificates-java* tiene una lista fija de versiones que no incluye la 8.

Por eso, tendremos primero que instalar este paquete desde los **backports** de Jessie:

`apt install -t jessie-backports  openjdk-8-jre-headless ca-certificates-java`

Luego ya podremos instalar el *JDK* sin problemas

`apt-get install openjdk-8-jdk`

# Seleccionar Java del sistema

En ambos casos, aunque hayamos instalado *Java 8*, nuestro sistema seguirá usando la versión 7 por defecto.

Para usar la 8 necesitamos seleccionarla con

`update-alternatives --config java`