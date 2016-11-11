![](https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcRT5BSIImyg9olMcWwjTgA0AQ4uhorwQ-FEiqEtsclBWOhmjRyP)

###Pasos para desarrollar un proyecto

El presente trabajo tiene como objetivo detallar como elaborar un proyecto en python, en este caso tenemos como ejemplo el ***Proyecto Transito.***

####Proceso de Desarrollo

Para empezar a crear un proyecto debemos primeramente seguir unos pasos como instalación de postgres que nos sirvira para la creación de la base de datos que mas adelante se conectara con el proyecto que se detalla a continuación:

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
     ó
sudo easy_install virtualenv
````````````````
####4. Abrimos una carpeta donde se creara el entorno con el siguiente comando:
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
Ya que hemos ejecutado todo estos comandos de instalación esta listo el entorno para proceder la creación del proyecto Transito en la cual primeramente creamos una base de datos con el nombre base_transito para lo cual ingresamos por medio del terminal de ubuntu a la base de datos postgres, seguimos los siguientes paso:

####7. Ingresando a la base de datos postgres  y creamos la base de datos:
````````````````
psql -U postgres
Create database base_transito owner postgres;
````````````````
![](https://github.com/lorenita06/academia_3.1/blob/master/base.png?raw=true)
####8. Una vez creada la base de datos procedemos a importar la base  teniendo en cuenta que debemos tener un archivo .sql. Entramos a la carpeta que se encuentra el archivo y ejecutamos el siguiente comando:
````````````````
psql -U postgres -W -h localhost base_transito < /home/lorena/Descargas/base-respaldo-sql
````````````````
![](https://github.com/lorenita06/academia_3.1/blob/master/importar.png?raw=true)
####Creación del proyecto en Django
####9. Activamos el entorno, luego ingresamos a la carpeta que va almacenar nuestro proyecto y procedemos a ejecutar el siguiente comando que nos permite crear un proyecto, en este caso el proyecto transito:
````````````````
django-admin startproject transito_ec
````````````````
![](https://github.com/lorenita06/academia_3.1/blob/master/proyecto.png?raw=true)
####10.  Ingresamos al proyecto
````````````````
cd transito_ec
````````````````
####11. Configurar la base de datos en settings.py con los datos de la base anteriormente creada de la siguiente manera:
````````````````
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'base_transito',
	'USER': 'postgres',
	'PASSWORD': 'lorena1234',
	'HOST': '127.0.0.1',
	'PORT': '5432',
    }
}
````````````````
![](https://github.com/lorenita06/academia_3.1/blob/master/pantalla3.png?raw=true)
####12. Una vez realizado la configuracion procedemos a ejecutar el comando _inspectdb_ que nos permitira determinar una representacion del codigo del modelo, leyendo el diseño de las tablas de la base de datos existente de la siguiente manera:
````````````````
python manage.py inspectdb > mimodelo.py
````````````````
![](https://github.com/lorenita06/academia_3.1/blob/master/pantalla5.png?raw=true)

####13. Una vez concluido los pasos anteriores solo nos quedaría crear nuestra aplicación de la siguiente manera:
````````````````
python manage.py startapp autos
````````````````
![](https://github.com/lorenita06/academia_3.1/blob/master/app.png?raw=true)

Se creara una carpeta autos dentro de nuestro proyecto transito_ec que sera nuestra aplicación. 
![](https://github.com/lorenita06/academia_3.1/blob/master/pantalla8.png?raw=true)
Para que funcione correctamente y poder visualizar en el admin procedemos a seguir los siguientes pasos:
####14. Agregar la app en el settings
![](https://github.com/lorenita06/academia_3.1/blob/master/pantalla9.png?raw=true)
####15. Copiamos el código del modelado del archivo mimodelo.py del proyecto en el archivo models.py de la aplicación
![](https://github.com/lorenita06/academia_3.1/blob/master/pantalla6.png?raw=true)
![](https://github.com/lorenita06/academia_3.1/blob/master/pantalla11.png?raw=true)
####16. Ejecutamos el siguiente comando que nos permitirá actualizar cambios que se haya realizado en el modelo :
````````````````
python manage.py makemigrations autos
````````````````
![](https://github.com/lorenita06/academia_3.1/blob/master/make.png?raw=true)
####17. Luego ejecutamos el siguiente comando para migrar la base de datos:
````````````````
python manage.py migrate
Si todo esta bien saldra OK
````````````````
![](https://github.com/lorenita06/academia_3.1/blob/master/migrate.png?raw=true)
####18. Para acceder al admin creamos un super usuario ejecutando el comando createsuperuser.

####19. Para concluir agregamos las clase en el archivo admin de la aplicación
````````````````
admin.site.register(Clasevehiculo)
admin.site.register(Combustibles)
admin.site.register(Provincias)
admin.site.register(Tipovehiculo)
admin.site.register(Vehiculos)
````````````````
####20. Una vez realizado todo los pasos anteriores ya se procede acceder al admin desde el navegador ejecutando lo siguiente:
````````````````
python manage.py runserver
````````````````
Nos aparecerá la siguiente pantalla donde ingresaremos el usuario y password creados anteriormente.
![](https://github.com/lorenita06/academia_3.1/blob/master/super.png?raw=true)
Una vez ingresado los datos correctamente ya podemos visualizar las tablas de nuestro modelado como se muestra en la siguiente pantalla:
![](https://github.com/lorenita06/academia_3.1/blob/master/admin.png?raw=true)
Hacemos clic en cualquier entidad se mostrara de la siguiente manera:
![](https://github.com/lorenita06/academia_3.1/blob/master/res.png?raw=true)