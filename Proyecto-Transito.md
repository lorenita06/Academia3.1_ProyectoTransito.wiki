![](https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcRT5BSIImyg9olMcWwjTgA0AQ4uhorwQ-FEiqEtsclBWOhmjRyP)

###Pasos para desarrollar un proyecto

El presente trabajo tiene como objetivo detallar como elaborar un proyecto en python, en este caso tenemos como ejemplo el ***Proyecto Transito.***

####Proceso de Desarrollo

Para empezar a crear un proyecto debemos primeramente seguir unos pasos como instalación de postgres que nos sirvira para la creación de la base de datos que mas adelante se conectara con el proyecto se detalla a continuación:

####1. Intalacion de postgres
````````````````
sudo apt-get update 
sudo apt-­get install postgresql
````````````````
####2. Instalación de Python
````````````````
sudo apt-get update
sudo apt-get install python.dev
sudo apt-get install python.dev tools
sudo apt-get install python-setuptools\
````````````````
####3. Una vez instalado los pasos 1 y 2 procedemos a crear un entorno virtual que nos permitirá mantener proyectos separados, cada uno con sus dependencias y versiones correspondientes como instalaciones de módulos específicos sin necesidad de instalar en todo el sistema y que a su vez si llegase a pasar un inconveniente en el transcurso del desarrollo del proyecto solo afectaría el entorno que esta trabajando, para lo cual ejecutamos los siguientes comandos para instalar un entono virtual:
````````````````
sudo easy_install pip
sudo pip install virtualenv
sudo easy_install virtualenv
````````````````
####4. Abrimos una carpeta donde creara el entorno con el siguiente comando:
````````````````
virtualenv /home/lorena/entonos/entorno1
````````````````
#### 5. Una vez creado el entorno procedemos activarlo con el siguiente comando:
````````````````
source /home/lorena/entonos/entorno1/bin/activate
Nota: Si desea desactivar el entorno colocar el comando deactivate
````````````````
#### 6. Cuando este activado el entorno procedemos a instalar Django:
````````````````
pip install ipython
pip install psycopg2
pip install django==1.8
````````````````
Ya que hemos ejecutado todo esos comandos de instalación esta listo el entorno para proceder la creación del proyecto Transito en la cual primeramente creamos una base de datos con el nombre base_transito para lo cual ingresamos por medio del terminal de ubuntu a la base de datos postgres, seguimos los siguientes paso:

####7. Ingresando a la base de datos postgres:
````````````````
psql -U postgres
````````````````
