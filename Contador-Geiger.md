![Contador Giger](https://img.staticbg.com/thumb/large/oaupload/banggood/images/B8/15/80a5542f-5a45-4f45-b3d8-52357cf4029f.jpg)

# Usando el contador Geiger con CatSat Zero
Esta sección ha sido especialmente creada para el lanzamiento de Soria, España

Lo primero que debes hacer es identificar el conector P3 de la tarjeta, para después conectar el arduino MKR1300 con la tarjeta de la siguiente manera:

**Geiger --- CatSat Zero**

GND    -->   GND

5V     -->   VCC

VIN    -->   digital 4

Ahora es necesario abrir el arduino IDE y abrir el ejemplo de "CatSat1_with_Geiger" para cargar el firmware al picosatelite, abrir el monitor serial y empezar a ver los datos

 
La unidad predeterminada es CMP, contador por minuto que podría ser convertido a uSv/h con el índice 151 (151CPM = 1uSv/h para el tubo M4011 GM).

## Calibración

Para calibración revisar el [documento](https://github.com/ElectronicCats/CatSatZero/blob/master/Expansions/DIY%20Geiger%20Counter%20Kit-v1.1/En_Calibration_GMv1.1.pdf) para el tubo M4011 GM

## Para checar que trabaja

Para probar la placa del sensor de radiación, hemos utilizado vidrio de americio y uranio.

**Prueba de gamma:**

Todos los tubos Geiger detectan la radiación Gamma que proviene de la radiación de fondo, por lo que al encender el Contador Geiger recibiremos un intervalo aleatorio de detecciones que normalmente va de 10 a 30 pulsos por minuto, dependiendo de factores como altitud, la ubicación, etc.

**Prueba Beta y Gamma:**

Para probar que nuestro Contador Geiger está detectando partículas Beta y Gamma, podemos usar Vaseline Glass. Este material contiene una cantidad muy pequeña de uranio (0.2%) generalmente en forma de óxido de diuranato. Este material tiene propiedades fluorescentes cuando se carga con luz ultravioleta.

![](https://www.cooking-hacks.com/media/cooking/images/documentation/geiger_counter_arduino_radiation_sensor_board/uranium_glass.jpg)

Vidrio de uranio

### Prueba alfa:

Para probar la detección Alpha, utilizamos americio, un elemento cuyo isótopo forma 241Am se usa en detectores de humo en una cantidad muy pequeña (0.2 μg).

![](https://www.cooking-hacks.com/media/cooking/images/documentation/geiger_counter_arduino_radiation_sensor_board/americium.jpg)

Cámara ionizante con americio extraído de un detector de humo.

## ¿Niveles peligrosos?

DE ACUERDO. Ahora puedo leer el nivel de radiación en mi casa, el jardín y el supermercado, pero ¿cómo puedo saber si este es un nivel normal o peligroso?

El peligro al exponerse a una fuente de radiación depende principalmente de dos factores. El nivel de radiación (μSv) y el período de exposición (t). Por este motivo, cuando las autoridades establecen los niveles máximos, utilizan la marca de radiación absorbida en un año entero. Este límite se establece en 50000μSv.

La cosa está en cuánto tiempo nos lleva recibir este nivel máximo. En condiciones normales, incluso después de un año, estaremos lejos de este punto con niveles cercanos a 3650μSv. Incluso si tenemos que recibir exámenes médicos, obtendremos 3000μSv para una mamografía o 20μSv para una radiografía de tórax. Lejos de los límites a menos que tenga que estar continuamente bajo pruebas.

La radiación de fondo común es de alrededor de 0.081μSv / h, por lo que en 1 año recibiremos 3650μSv.

De todos modos, ser capaz de medir niveles por encima de 0.1μSv / h puede proporcionarnos información valiosa de valores anormales al analizar la piel, las herramientas o incluso los alimentos de las personas.

Si calculamos el promedio (por hora) de radiación que obtenemos al dividir el nivel máximo entre el número de horas en un año (50000μSv) / (24 * 365) = 5.70μSv / h de radioactividad máxima por hora. En Fukushima, el 21 de marzo, el nivel fue de 7.47μSv / h.

**Algunos otros niveles de referencia (¡solo el valor nominal no el tiempo expuesto!):**

* 10 μSv - La radiación promedio que recibió hoy
* 40 μSv: la radiación que recibe al tomar un vuelo desde Nueva York a L.A.
* 100 μSv: la radiación que recibe durante una radiografía dental
* 800 μSv - Dosis total de radiación en la isla Three-Mile durante el accidente
* 3000 μSv - dosis de radiación de una mamografía
* 3600 μSv: radiación promedio que un ciudadano de los EE. UU. Recibe en un año de todas las fuentes
* 50000 μSv - dosis ocupacional anual máxima permitida (EE. UU.)
* 100000 μSv: la dosis anual más baja probablemente está relacionada con un mayor riesgo de cáncer
* 2000000 μSv - Intoxicación severa por radiación (a veces fatal)

### Referencias

[Fuente](https://www.cooking-hacks.com/documentation/tutorials/geiger-counter-radiation-sensor-board-arduino-raspberry-pi-tutorial)