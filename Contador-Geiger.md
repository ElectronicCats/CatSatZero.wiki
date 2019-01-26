Usando el contador Geiger con CatSat Zero

Lo primero que debes hacer el identificar el conector P3
GND --> GND
5V  --> VCC
VIN --> digital 2

En el arduino IDE abrir el ejemplo de "CatSat1_with_Geiger"



cargar el firmware al picosatelite el programa, abrir el puerto serial y empezar a ver los datos

 
La unidad predeterminada es CMP, contador por minuto que podría ser
convertido a uSv / h con el índice 151 (151CPM = 1uSv / h para M4011 GM
Tubo).