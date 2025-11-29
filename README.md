Sensor de Pulsos Cardíacos con Arduino y LCD.

Este proyecto permite medir la frecuencia cardíaca (latidos por minuto) utilizando un sensor analógico de pulso, un Arduino y una pantalla LCD 16x2.
Incluye un filtro paso-bajos para suavizar la señal y un sistema de detección de picos para contar latidos de forma precisa.

Características principales

* Lectura del pulso desde A0.

* Filtrado digital de la señal con coeficiente configurable.

* Detección de picos (latidos) evitando falsos positivos.

* Cálculo de LPM (Latidos Por Minuto) cada 15 segundos.

* Visualización en pantalla LCD 16x2 (modo 4 bits).

* Indicador LED integrado (pin 13) para señalar cada latido detectado.

* Salida serial opcional (9600 baudios).

Componentes necesarios:

* Arduino UNO.

* Sensor de pulso analógico (KY-039, KY-039B, infrarrojo o fototransistor)

* Pantalla LCD 16x2

* Potenciómetro para contraste del LCD (opcional)

* Cables y protoboard

¿Cómo funciona?
* Filtrado de señal

Se aplica un filtro paso-bajos con:

valorFiltrado = factor * valorAnterior + (1 - factor) * valorLeido


Reduce ruido y suaviza lecturas.

* Detección de latidos

Un latido se considera válido cuando:

La variación supera el valor máximo actual.

Pasaron al menos 300 ms desde el último latido.

* Cálculo de LPM

Cada 15 segundos se calcula:

LPM = latidos * 4


Porque 15 segundos × 4 = 60 s.

* Visualización

Los resultados se imprimen en:

Pantalla LCD

Monitor Serial

* Uso

Conecta los componentes según el esquema.

Carga el programa en el Arduino.

Inicia el monitor serie (opcional).

El LED del Pin 13 parpadeará con cada latido.

Cada 15 segundos aparecerá en la pantalla el valor LPM.
