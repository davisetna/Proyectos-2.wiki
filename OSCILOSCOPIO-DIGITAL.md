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

# Etapas del proyecto:

**Etapa I:**

El ADC del micro convierte una cantidad física continúa (generalmente voltaje) a un número digital que representan la amplitud de dicha cantidad. La conversión implica un cuantización de la entrada por lo que se produce un pequeño error al realizar la conversión. De la conversión del ADC lo que se obtiene, en decimal, es un número entre 0 y (2^12)-1=4095 (que es la resolucion de 12 bits del convertidor) y como el microprocesador es de 8 bits, el valor obtenido del ADC necesita de dos bytes para ser represento, donde el primer byte tendrá los 4 bits más significativos en cero y se representará el valor obtenido del ADC entre los 4 bits menos significativos del primer byte y el segundo byte completo. 

El protocolo de comunicación entre el micro y la PC consiste en el envió de cuatro bytes; donde el primer byte tiene los dos bits mas significativos en 00 (que hacen de bandera), el bit más significativo de los otros tres bytes están en 1, el segundo bit más significativo del segundo, tercer y cuarto byte representan un canal digital cada uno, los 6 bits menos significativos del primer byte representa los 6 bits más significativos del primer canal analógico y los otros 6 bits menos significativos de este canal están representados en los 6 bits menos significativos  del segundo byte; de  manera análoga se representa el segundo canal analógico con los 6 bits menos significativos del tercer y cuarto byte. 
Por ejemplo: 

Canal analógico uno:   1 1 1 1 1 0 1 0 1 1 0 1

Canal analógico dos:   0 1 0 0 1 1 1 1 0 1 1 0 

Canal digital 1 :   _apagado_. Canal digital 2 :   _encendido_. Canal digital 3 :   _encendido_.  

Lo que recibiría la PC sería:    0 0 1 1 1 1 1 0_    1 0 1 0 1 1 0 1_    1 1 0 1 0 0 1 1_    1 1 1 1 0 1 1 0

Para enviar los datos obtenidos del ADC (los voltajes de los dos canales analógicos) y la data de los canales digitales, se programó el microcontrolador en CodeWarrior, se declaró un arreglo donde se almacenarían los 4 bytes, y haciendo uso de álgebra booleana se entramó cada byte de acuerdo al protocolo antes descrito y se envió en bloque completo, para mas detalle ir al código main.c adjuntado. 

Como la adquisición de datos de la señal para cada canal analógico se  hace con un ancho de banda de 1kHz, el muestreo se debe hacer, al menos, al doble de esta frecuencia para evitar el efecto de aliassing o solapamiento, es decir, se debe  muestrear a 2kHz, o que cada 500 microsegundos el ADC debe tomar una muestra. Esto en el código de Codewarrior se representa con un TimeInter configurado a 500us, que gracias a una variable que sirve de bandera hace que el código que esta en main.c se vuelva a ejecutar cada 0.5ms. 

Se modificó la frecuencia del clock del CPU al máximo posible (9MHz) para optimizar el desempeño del micro. Se bajó al mínimo el tiempo de conversión del ADC (a 6.15 microsegundos). Y se configuró la tasa de baudios para la comunicación por puerto serial en 115200 baudios por segundo.

**Etapa II**

Para recibir por puerto serial en la PC, leer los datos, desentramar, graficar y hacer la interfaz se utilizó Processing, cuyo código llamado "osciloscopio" está adjuntado. Para obtener los dato por puerto serial processing tiene comandos que facilita esta acción.  Para la lectura de datos, se debía comprobar primero que el byte leído comenzara por 00 para poder proseguir, luego se almacenaba en arreglos temporales 
 

**Etapa III**
La última etapa del proyecto consiste en el circuito de protección que consta principalmente de un LM324, un 7434 y un regulador de 5V que permiten que las señales que le entran a la tarjeta no sobrepasen el voltaje que permite el micro (MC9S08QE128)

# RESULTADOS


# CONCLUSIONES
