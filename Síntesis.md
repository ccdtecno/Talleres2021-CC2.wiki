**Objetivos de la sesión**
- Amplitud
- Frecuencia
- Formas de onda
- Envolventes


**Contenido**

* Amplitud: Cambio de presión durante las compresiones y refacciones. En una onda, es la altura o volumen. 

### amp = new p5.Amplitude();

* Frecuencia: Número de veces que un evento se repite por alguna unidad de tiempo. Velocidad a la que nuestras partículas en un medio vibran hacia adelante y hacia atrás en una unidad de tiempo. Esta unidad son los hertz.

1 HERTZ = 1 CYCLE/ SECOND 

440 HERTZ = 440 CICLOS/SECOND 



** Formas de onda: **

* sine, triangle, sawtooth or square.

###  wave = new p5.Oscillator();
###   wave.setType('square');

* ADSR (Attak, Decay, Sustain, Release)

###   env = new p5.Env();
###   env.setADSR(0.6,0.5,0.8,0);
###   env.setRange(0.8,0);

**Reto**

Configura una envolvente y crea un instrumento. Crea un slider para controlar un parámetro como la frecuencia o amplitud del instrumento. 

**Links**

