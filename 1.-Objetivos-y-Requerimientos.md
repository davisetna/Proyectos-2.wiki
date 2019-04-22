# Objetivo General:
Desarrollar un osciloscopio digital haciendo uso de una tarjeta de desarrollo (DEMOQE128).

# Objetivos Específicos:

* Diseñar un protocolo de comunicación entre el microprocesador de la tarjeta y la computadora.
* Instaurar el protocolo diseñado en el microprocesador para el procesamiento y envió de datos por puerto serial.
* Desarrollar un código capaz de leer y graficar los datos obtenidos por puerto serial.  
* Crear una interfaz gráfica para poder interactuar con el osciloscopio y visualizar las señales.
* Montar un circuito de protección para evitar quemar el microcontrolador.

# Requerimientos Técnicos:

* El proyecto debe hacer uso de un mínimo de dos canales analógicos más dos canales digitales
* Las señales provenientes de los canales de adquisición deben ser procesadas por el microcontrolador, cuidando mantener el sincronismo y la concurrencia de procesos.
* La conversión analógica digital debe hacerse a 12 bits.
* La adquisición debe hacerse con un ancho de banda de 1kHz para cada canal.
* Velocidad 115200 baudios/seg. 

