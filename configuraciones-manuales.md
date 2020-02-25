# dependencias
si recien has clonado el proyecto o te has bajado los cambios de una nueva rama y al correrlo no te reconoce alguna dependencia, usa `npm install` en la consola de comandos de node parado en el directorio raíz del proyecto react. Existe un comando de react-native-cli que instala y enlaza dependencias nativas, intenta `react-native install <dependencia>` para instalar siempre que sea posible.
# ejecución en dispositivos físicos
En este [enlace](https://facebook.github.io/react-native/docs/running-on-device) hay una explicación detallada de como ejecutar sobre dispositivos físicos. Puede que tengas problemas con el Metro server, si es asi, intenta en la consola de comandos `adb -s <device name> reverse tcp:8081 tcp:8081` cambiando `<devise name>` por el nombre que te devuleva `adb devices`.
Puede que tengas problemas de compilación durante el `react-native run-android` que dicen que no pudieron leer o eliminar una dirección, intenta limpiar el proyecto con `cd android&gradlew clean&cd ../`, que es como ejecutar un clean en android studio; asegurate de abrir la consola con permisos de administrador.
# credenciales de APIs
por seguridad, los archivos que contienen claves de autenticación se ignoran al momento de subir los cambios al origen remoto, por lo que es necesario que cada desarrollador los tenga.
## firebase
el archivo de las credenciales debe tener la dirección `./src/database/init.js` y su estructura es así:

`const firebaseConfig = {
  apiKey: "<clave api web>",
  authDomain: "<ID del proyecto>.firebaseapp.com",
  databaseURL: "https://<ID del proyecto>.firebaseio.com",
  projectId: "<ID del proyecto>",
  storageBucket: "<ID del proyecto>.appspot.com",
  messagingSenderId: "<cloud messaging/ID del remitente>",
  appId: "<ID de la app>",
};
export default firebaseConfig;`

ingresa a la consola de firebase, entra al proyecto y en la configuración de la app móvil registrada "tareas a tiempo" podrás encontrar todos los ids y claves del proyecto y de la app.

ingresa a la consola de firebase, entra al proyecto y en la configuración de la app móvil registrada "tareas a tiempo" podrás descargar el _google-servises.json_; colócalo en el directorio _app_ de _android_ del proyecto react; su dirección deberia quedar asi: `/android/app/google-services.json`.