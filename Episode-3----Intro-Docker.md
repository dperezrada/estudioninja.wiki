# Episode 3 - Intro to Docker
## Instalar
### Ubuntu 14.04

    sudo apt-get update
    sudo apt-get install docker.io

### Mac/Windows

Revisa la página http://boot2docker.io/ e instala el ejecutable de boot2docker


## ¿Qué es docker?

En palabras muy simples es una herramienta que te permite manejar máquinas virtuales, pero que promete algunas mejoras interesante sobre lo que ya existe.

### ¿Qué diferencia existe con las máquinas virtuales tradicionales?

Estamos acostrumbrados a Virtualbox, Vagrant, etc. ¿Entonces para que necesitamos Docker?

#### Estructura
Las máquinas virtuales tradicionales:

![image](https://ninjatech.s3.amazonaws.com/images/traditional_virtualmachine.png)

Las máquinas virtuales en docker:

![image](https://ninjatech.s3.amazonaws.com/images/dockermachine.png)

#### Velocidad de partida
![image](https://ninjatech.s3.amazonaws.com/images/docker_vs_vms_start_stop_time.png)
From: http://www.slideshare.net/Flux7Labs/performance-of-docker-vs-vms?related=4)


#### Uso de Disco

Si tenemos una máquina virtual con ubuntu de 1GB y levantamos 10 instancias.

*  Virtual machine: aprox  10GB
*  Docker: aprox 1GB



## Algunos conceptos
### Image
Es un archivo de sólo lectura, que nunca cambia y contiene información sobre un sistema operativo y/o instalación de aplicaciones.

Es similar a las AMIs de AWS.

Una imagen puede estar conformada por varias capas. Por ejemplo en la siguiente imagen vemos como se compone una imagen:

![image](https://ninjatech.s3.amazonaws.com/images/docker_image.png)

##Union mount

Permite unir varios sistemas de archivos o carpetas, para estar disponibles como uno.

### Container

Cuando instanciamos una imagen, obtenemos un container. Básicamente utiliza Union mount, para "pegar" la imagen que es sólo de lectura, con una parte de es de escritura. 

En analogía a AWS, esto sería como una instance de Ec2.

En la imagen vemos un ejemplo de container: 

![image](https://ninjatech.s3.amazonaws.com/images/docker-filesystems-busyboxrw.png)


En este caso, uno instancia la imagen de Apache, que mira si tiene un padre (que lo tiene) en este caso emacs y lo apenda. Luego se repite este proceso hasta llegar a la imagen base.

Un container puede pasar a ser una image, al hacer commit del container (lo veremos más adelante)


### Volume

Es una carpeta, que no utiliza el union mount y que puede ser compartido con uno o varios containers. Los volume son persistentes, hasta que ningun container los utiliza.

Esta carpeta se pasa desde el host.


## Ports

Para un container podemos abrir puertos para conectarnos desde el la máquina host.

## Link containers

En docker podemos conectar distintos container, para que puedan comunicarse entre ellos.

Por ejemplo si tenemos un servicio Web en un container, podemos conectarlo con mysql que esta corriendo en otro container.


## Usando Docker
### Creando nuestra primer container

Mucho blabla, vamos a probar docker y levantar nuestra primera máquina. Levantaremos un ubuntu:14.04

    docker run -i -t ubuntu:14.04 /bin/bash

Veremos algo del tipo:

    root@89ec35eb2bc3:/#
    
Esto nos permite ejecutar el comando */bin/bash* utilizando la *image*  ubuntu:14.04. Los parámetros -i (interactive) y -t (Allocate a pseudo-TTY), ambos son necesarios cuando queremos levantar un container de manera interactiva.


Instalemos algo a nuestra instancia, gawk por ejemplo
    
    root@89ec35eb2bc3:/# gawk
    bash: gawk: command not found
    root@89ec35eb2bc3:/# apt-get install -y gawk

Salgamos de la instancia

    root@89ec35eb2bc3:/# exit
    exit

Ahora podemos comitear el container y dejarlo como image

    docker commit 89ec35eb2bc3 ubuntu_gawk
    87ad49e9fa571cf959a0121a8bd5b14c4ba9e3be732352f8d1f4ec6d692a31c9

Ahora levantemos un *container* con la *image* ubuntu_gawk

    docker run -i -t ubuntu_gawk /bin/bash
    root@9cc6cc80f067:/# gawk '{print $1,$2}' /var/log/dpkg.log
 
Y como vemos ya tenemos instalado gawk
    

### Container con Volume

Levantaremos un *container* con un volumen

    docker run -i -t -v $PWD:/mydata ubuntu:14.04 /bin/bash
    root@8ae1ca7e1642:/# ls -l /mydata/

Creando un volumen para reutilizar

    docker create -v $PWD:/datadata --name datadata ubuntu:14.04
    af4841e567bd47539fcf3967f9e7dbd8c16974db963daedd87ed0d496f296a6d

Luego podemos crear una o varias instancias con este volumen (ej: data de mysql o  mongodb)

    docker run -i -t  --volumes-from datadata ubuntu:14.04 /bin/bash
    ls -l /datadata/


### Primer servicio Web


    apt-get install python -y
    docker run -i -t  -p 10001:8000 ubuntu:14.04 /bin/bash  
    cd /var/log/

    python -m SimpleHTTPServer

En mac tenemos que ver cual es la ip para acceder a docker

    boot2docker ip
    192.168.59.103
    
Luego accedemos a http://192.168.59.103:10001/

### Ejemplo un poco más complejo

Digamos en un proyecto tenemos que utiliza la siguiente configuración:

 * Python
 * Elasticsearch
 * Mysql
 
Levantemos este ambiente de desarrollo.


Levantemos mysql:

    docker run -e MYSQL_ROOT_PASSWORD='root' --name='db_linking_example' mysql

Levantemos elasticsearch:

    docker run --name='elastic_linking_example' elasticsearch

Levantemos una instancia para python y linkeamos a elasticsearch y mysql.

    docker run -i -t --name='linking_example' --link elastic_linking_example:elasticsearch_1 --link  db_linking_example:db1 ubuntu /bin/bash


Creamos un archivo llamado index.py, con nuestro programa python:

    # -*- coding: utf-8 -*-
    from random import randint
    from datetime import datetime
    from elasticsearch import Elasticsearch

    elastic = Elasticsearch(['elasticsearch_1']) #Gracias a la autoconfiguración de /etc/hosts
    id = randint(1, 100000)
    elastic.index(index="my-index", doc_type="test-type", id=id, body={"any": "data", "timestamp": datetime.now()})
    print elastic.get(index="my-index", doc_type="test-type", id=id)


Instalamos las dependencias:

    apt-get update
    apt-get install python python-pip
    pip install elasticsearch

y executamos

    python index.py


### Dockerfile

Existe un archivo llamado Dockerfile, que se define,  para que cuando levantemos una imagen, ya haya ejecutado algunos comandos. Tomando el ejemplo anterior, el docker file se vería así:

    FROM ubuntu:14.04

    RUN apt-get update && apt-get install -y \
      python \
      python-pip

    RUN pip install elasticsearch

    WORKDIR /usr/src/app

    CMD '/bin/bash'


Creamos una instancia con el siguiente commando

    docker build -t linking_example_image .


    docker run -i -t --link elastic_linking_example:elasticsearch_1 --link  db_linking_example:db1 linking_example_image 



## Otros comandos de utilidad

 * docker ps (-a)
 * docker images (-a)
 * docker rm
 * docker rmi

## Tareas para la casa

* Revisar las imagenes que hay en: [hub.docker.com](https://registry.hub.docker.com/search?q=library)
  - En particular las de Platanus https://registry.hub.docker.com/u/platanus
* Revisar [Fig.sh](http://www.fig.sh/)
