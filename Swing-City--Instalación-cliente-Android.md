# Aplicaciones a instalar para Android
Desde los siguientes Links deben bajarse estas dos aplicaciones.
* [ODK Collect](https://play.google.com/store/apps/details?id=org.odk.collect.android&hl=en)
* [ZXing Barcode Scanner](https://play.google.com/store/apps/details?id=com.google.zxing.client.android&hl=en)

# Configuración inicial
Una vez instaladas las apps deben realizar este paso por única vez. Luego las actualizaciones se harán automáticamente cuando actualizan el formulario. Es posible que el nombre de los menús estén en castellano, pero es básicamente lo mismo.

* Al abrir ODK Collect se verá la siguiente pantalla 

![](https://camo.githubusercontent.com/4abb93d5b4214bb9a50ed175b8a711e400aa3536/68747470733a2f2f6661726d362e737461746963666c69636b722e636f6d2f353331362f31343035383032383433395f356361636133646265635f6e2e6a7067)

* Apretar el botón de menú como se muestra a continuación 

![](https://camo.githubusercontent.com/2ba7efc3da9ab6bb3c3cb093a9a10697855be1f2/68747470733a2f2f6661726d362e737461746963666c69636b722e636f6d2f353139332f31343234313435323638315f396461636466653437385f6e2e6a7067)

* Ir a _General Settings_ 

![](https://camo.githubusercontent.com/a4c689e15ab5d3015ffd8ba62b3ef981f1bd5d60/68747470733a2f2f6661726d362e737461746963666c69636b722e636f6d2f353438342f31343234313435323133315f363837363336386464665f6e2e6a7067)

* En la sección _Server Settings_ poner como URL ```https://odk.ona.io/themis```.
* Ir a _Get Blank Form_ y elegir el formulario que se llama *asistencias-pagos*. (Para hacer pruebas utilizar el formulario *pruebas-asistencias-pagos*)

Se debe repetir este último paso para actualizar el formulario en caso de que haya cambios en el cronograma de clases.

# Completado de formularios

* Apretar _Fill Blank Form_ (o su equivalente en castellano)
* Elegir el formulario *asistencias-pagos*
* Completar el formulario. Se pueden agregar varios alumnos en el mismo formulario indicando que se quiere insertar un nuevo grupo. En caso de que el lector de tarjeta no ande por cuestiones de luz, se puede introducir el número de tarjeta en forma manual.
* Cuando se disponga de conexión 3G o Wifi, usar las opción _Send Finalized Form_ para enviarlos al servidor.

Notar que se puede configurar, desde _General Settings_ para que se manden siempre que haya wifi o plan de datos disponibles para no tener que hacer manualmente el último paso. El cuidado de este seteo tiene que está en que una vez que cierran el formulario se envía, sin posibilidad de corregirlo.

El formulario se puede ver y completar también en https://7gwnm.enketo.org/webform .