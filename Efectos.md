**Objetivos de la sesión**
- Paneo
- Filtros
- Delay
- Reverberación
- Distorsión
- Compresión


**Contenido**

* pan() El rango puede posicionarse en un sistema estéreo entre Left (-1) y Right (1)

* Filtros: lowpass, highpass, bandpass

* Delay  - delay = new p5.Delay(); -  process(Signal, [delayTime], [feedback], [lowPass])

* Reverb  - reverb = new p5.Reverb(); - process(src, [seconds], [decayRate], [reverse]) Este efecto permite la simulación de diferentes espacios físicos. Creando profundidad del sonido. 

* Distorsión -  disto = new p5.Distortion();   - process([amount=0.25], [oversample='none'])

* Compresión - comp = new p5.Compressor(); - proceso (src, [ataque], [rodilla], [relación], [umbral], [liberación])

**Reto**

* Genera una onda y añade los diferentes efectos para crear diferentes resultados. 


**Links**

