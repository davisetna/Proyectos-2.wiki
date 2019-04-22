Un osciloscopio digital es un sistema de adquisición de datos el cual consiste en un conjunto de elementos acoplados que trabajan primero para la toma de muestras de las variables físicas, luego esta muestra continúa por un canal de acondicionamiento y sigue a la tarjeta de desarrollo (DEMOQE128) que se encarga del muestreo y la conversión de los datos analógicos a datos digitales inteligibles por la computadora o el dispositivo electrónico a utilizar para el análisis de dichos datos.

La variable física a medir es voltaje, pero como el microprocesador de la tarjeta trabaja entre 0 y 3 voltios, es necesario mantener la señal en este rango y así evitar perjurias, de esto se encarga el canal de acondicionamiento, que se muestra en el siguiente diagrama de bloques (Figura 1):

__________


Una vez la señal esté acondicionada pasa a la etapa digital que inicia con el ADC de la tarjeta de desarrollo (DEMOQE128), en esta etapa el conversor trabaja a 12 bits con 2^12-1 = 4095 niveles para representar una señal analógica. Antes de iniciar la conversión se debe muestrear la señal, como uno de los requerimientos técnicos es que cada canal analógico tenga un ancho de banda de 1kHz, esto implica que la frecuencia de muestreo debe ser de al menos 2kHz para evitar el solapamiento o el afecto alliassing como establece el teorema de Nyquist.

