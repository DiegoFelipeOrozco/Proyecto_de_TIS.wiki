# dependencias
si recien has clonado el proyecto o te has bajado los cambios de una nueva rama y al correrlo no te reconoce alguna dependencia, usa `npm install` en la consola de comandos de node parado en el directorio raíz del proyecto react.
# credenciales de APIs
por seguridad, los archivos que contienen claves de autenticación se ignoran al momento de subir los cambios al origen remoto...por lo que es necesario que cada desarrollador los tenga.
## firebase
ingresa a la consola de firebase, entra al proyecto y en la configuración de la app móvil registrada "tareas a tiempo" podrás descargar el _google-servises.json_; colócalo en el directorio _app_ de _android_ del proyecto react...su dirección deberia quedar asi: `/android/app/google-services.json`.