> # Guía de desarrollo

## nvm

Instalar nvm (requiere `curl`):  
```curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash```

Luego cerrar y abrir la terminal nuevamente.

## Node y npm
Instalar Node 8 con
`nvm install 8`

## Levantar la aplicación

Instalar dependencias: `npm i`

Instalar dependencias de frontend: `cd client && npm i`

Tambien, para resumir la instalacion de las dependencias del cliente y servidor se puede correr un script que ya tiene escrito estos comandos:  ```sh update.sh```

Levantar la aplicación: `npm run dev`

## Testing

`npm test`

## Levantar postgreSQL

Si se levanta la aplicación via docker, el contenedor db se encarga de esto. Si se quisiera instalar en el host, se hace mediante los siguientes comandos:  
```
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
pg_ctl -D /usr/local/var/postgres start
pg_ctl -D /usr/local/var/postgres stop
```
Luego instalar sequelize globalmente, va a dar comandos útiles para manejar la base de datos:  
```
npm install -g sequelize-cli
npm install --save sequelize-cli
```  
Luego podemos ejecutar los siguientes comandos:  
* `sequelize db:create` crea la base de datos 'shared_server_development' acorde a lo especificado en server/config/config.json (necesita un usuario 'root' sin password, que se puede crear entrando a la consola de postgres `psql` e ingresando `CREATE ROLE root WITH LOGIN SUPERUSER;`)
* `sequelize db:migrate` crea las tablas tal como se especifica en server/migrations
* `sequelize model:create` crea el modelo y la migración que crea su correspondiente tabla (ej: `sequelize model:create --name Todo --attributes title:string`)  

Si hay problema de autenticacion debe ejecutar los siguientes comandos:  
```
psql -c "CREATE USER postgres WITH PASSWORD 'postgres';" -U postgres
psql -c "CREATE DATABASE development;" -U postgres
```
para esos dos comandos te va a pedir un password el cual es: ```postgres```. En caso de rechazarlo deben cambiar el pasword a postgres de la siguiente manera:  

* Agregar esta linea:  
```
# Database administrative login by Unix domain socket
local   all             postgres                                md5
```
en el archivo ```/etc/postgresql/9.5/main/pg_hba.conf``` . Luego ejecutar:  
```
sudo -u postgres psql
```
Y en el prompt resultante ejecutar:  
```
ALTER USER postgres PASSWORD 'postgres';
```
Finalmente, en caso de tener el mismo problema consultar lo siguientes links: 
```
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04
https://askubuntu.com/questions/413585/postgres-password-authentication-fails
https://stackoverflow.com/questions/7695962/postgresql-password-authentication-failed-for-user-postgres
```

Esta explicacion viene porque la idea es tener un ROLE en postgres con nombre de usuario postgres y contraseña postgres  

Luego levantar el server, y probar. Por ejemplo, en este caso se creó un record (POST) para luego buscarlo (GET).
Instalarlo en la máquina, levantarlo ejecutando `mongod` en una terminal.
Luego levantar el server, y probar. Por ejemplo, en este caso se creó un record (POST) para luego buscarlo (GET).

```bash
user@machine: ~ $ curl --header "Content-Type: application/json" --request POST --data '{"attr1":"value1","attr2":"value2"}' http://localhost:5000/a-model/
user@machine: ~ $ curl http://localhost:5000/a-model/
```

## Correr migraciones en heroku

`heroku run sequelize db:migrate --app taller2-shared-server`

(Esto es algo que travis realiza en cada push a master, pero por algún motivo se puede necesitar hacer manualmente)

## Levantar docker
Para levantar docker se tiene que correr en la raiz del directorio del repositorio el comando ```sh init.sh``` que es un script que levanta la imagen con un nombre determinado, luego ejecuta docker compose a traves de otro script llamado ```dev.sh``` y finalmente crea las tablas y migraciones a traves del script ```database.sh```.  

Para ejecutar de ahora en mas docker se debe ejecutar solo el comando ``` sh dev.sh ```.    

Esto esta basado en el siguiente tutorial, con ligeras modificaciones:
https://taylonr.com/creating-a-nodejs-development-environment-with-docker/  

Lo que se hizo fue crear tres contenedores (web, db, migration). Web es el contenedor principal donde corre la aplicacion, db es el contenedor donde corre la base de datos y migration es un contenedor que crea las tablas y hace la migracion.  
Si vemos el archivo ```docker-compose.yml``` podremos ver estos tres contenedores. El contenedor migration usa un script llamado ``` wait-for-it.sh ``` que espera a que el contenedor de la base de datos (db) este disponible. Y ademas vemos que el contenedor web depende de db y migration ya que esto le dice a docker de que antes de hacer algo con el servicio web, necesita que los servicios db y migration esten corriendo.  
Lo mismo ocurre con el servicio migration que depende  de db.

## Configuracion de travis

La configuracion de travis consta principalmente del archivo .travis.yml. Este guarda dos variables de entorno:
```
NODE_ENV=test_travis 
DATABASE_URL="postgres://postgres:postgres@127.0.0.1:5432/test_travis"
```
Estas nos dicen sobre que base de datos se va a trabajar (test_travis) y ademas pasamos la url donde se especifica el puerto de la base de datos (5432), la direccion ip (127.0.0.1) el usuario y contraseña de la misma (postgres:postgres), el tipo de base de datos (postgres://). Su formato es el siguiente: 

```
'postgres://user:pass@example.com:5432/dbname'
```
Luego tenemos una seccion llamada before_script donde se ejecutan comandos para incializar la base de datos:  
```
before_script:
- psql -c "CREATE DATABASE test_travis;" -U postgres
- mkdir config && cp database.travis.yml config/database.yml
- node scripts/db/liftDb.js
```
Vemos que se crea la tabla de test_travis, se crea una carpeta config con datos de otro archivo que possee informacion sobre la base de datos como se ve a continuacion:  

```
postgresql: &postgresql
adapter: postgres
username: postgres
password: postgres
database: test_travis
```
Y finalmente se ejecuta un script que se llama ```scripts/db/liftDb.js``` el cual hace un drop a la tabla, la crea y hace la migracion. Cuidado! Si la tabla no existia, cuando haga el drop, travis fallara y en ese caso el script debe ser modificado contemplando esa posibilidad.  

Luego se corren las pruebas en script con el comando ```npm test``` y despues en el after_success se corren los coveralls: ```npm run coverage```. Luego esta la configuracion del deploy de heroku.

## Explicacion de que tipo de datos recibe el endpoint shipment-cost
__daytrips:__ Es un entero (int) que representa la cantidad viajes en el día.  
__monthtrips:__ Es un entero (int) que representa la cantidad viajes en el día.  
__antiquity:__ Representa la antiguedad del cliente en años (int)  
__email:__ es una cadena de caracteres del email del cliente  (string)  
__userScore:__ Es el puntaje del usuario dentro de la aplicación  
__paymentMethod:__ Es el modo de pago del cliente, el cual puede ser por credit, debit, cash (string)  
__distance:__ es la distancia en kilometros entre el app server y el cliente (float)  
__latitude:__ es la latitud de la ubicacion del cliente (float)  
__longitude:__ es la longitud de la ubicacion del cliente (float)  
__tripDate:__ es la fecha del envio del cliente (string: YYYY/MM/DD)  
__tripTime:__ es el horario al cual se realizara el envio (string: HH:MM)  