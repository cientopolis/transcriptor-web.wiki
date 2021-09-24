### Requerimientos
- transcriptor-backend instalado en modo productivo ([guía](https://github.com/cientopolis/transcriptor-backend/wiki/Despliegue-en-Ambientes-Productivos))
- npm
- Angular CLI

### Preparacion
Descargamos el codigo del Repositorio
```
$ git clone https://github.com/cientopolis/transcriptor-web.git
```

Nos paramos sobre el directorio del proyecto
```
$ cd transcriptor-web
```

### Configuración del proyecto

Instalamos las dependencias
```
$ npm install
```

Configuramos la url de la api desde el archivo de configuracion del ambiente productivo
```
$ nano src/environments/environment.prod.ts
```
en la clave `apiUrl` asignamos la direccion base del backend por default `http://localhost:8080`


Compilamos el proyecto
```
$ ng build --prod
```
este comando nos generará el directorio `dist` en la raiz del proyecto con los archivos compilados

Copiamos y Renombramos el directorio generado en la carpeta donde apache sirve los archivos, en esta guia los usaremos `/var/www/html`.
```
$ cp -R dist /var/www/html
$ mv dist transcriptor-web
```

### Configuracion de apache

Editamos el archivo de configuracion `transcriptor.conf` (generado en la instalacion de transcriptor-backend)
```
$ sudo nano /etc/apache2/sites-available/transcriptor.conf
```

Agregamos al final las siguientes lineas
```
Listen 80

<VirtualHost *:80>
    DocumentRoot /var/www/html/transcriptor-web
    ServerName localhost #reemplazar con el dominio

    # Relax Apache security settings
    <Directory /var/www/html/transcriptor-web>
      Allow from all
      Options -MultiViews
      # Uncomment this if you're on Apache >= 2.4:
      Require all granted
    </Directory>
</VirtualHost>
```

Reiniciamos el servicio apache2
```
$ sudo systemctl restart apache2
```

#### Ingresamos al sitio
