Bitacora-proyecto-lowtech.md 

# Morfologías Reactivas

**Plataforma modular de creación cinética sensible al entorno.**

**Estudiante:** Valentina Garrido

---

# 01. Marco del problema

## Fenómeno

**Fenómenos ambientales imperceptibles**

Diversas condiciones ambientales se encuentran en constante transformación, pero muchas de sus variaciones no son directamente perceptibles a través de nuestros sentidos. Fenómenos como la presencia de material particulado suspendido en el aire suelen detectarse mediante instrumentos de medición y representarse a través de cifras, gráficos o indicadores.

Esta situación genera una distancia entre los fenómenos que ocurren en nuestro entorno y nuestra capacidad de percibirlos directamente.

Surge así la oportunidad de explorar formas alternativas de representar estos fenómenos, transformando datos ambientales en experiencias físicas y perceptibles.

**Tensión:** ¿Cómo hacer perceptible un fenómeno ambiental mediante el movimiento y la interacción con un objeto físico?

# Contexto / usuario-actor

Las personas conviven diariamente con fenómenos ambientales cuyas variaciones no siempre pueden percibir directamente. Aunque estas condiciones forman parte de su entorno cotidiano, su observación e interpretación suelen depender de instrumentos de medición y representaciones técnicas, como cifras, gráficos e indicadores.

Desde esta perspectiva, surge la oportunidad de explorar otras formas de aproximación a la información ambiental, que permitan a personas sin conocimientos especializados relacionarse con estos fenómenos mediante experiencias físicas, sensoriales y participativas.

La participación activa permite ampliar esta relación, pasando de la observación de información a la exploración de sus manifestaciones físicas, donde las personas pueden intervenir, experimentar y observar distintas respuestas.

En este contexto, los espacios expositivos y culturales, como museos, galerías y centros culturales, se presentan como posibles escenarios para desarrollar experiencias abiertas a un público diverso, favoreciendo la exploración y la interacción con fenómenos ambientales.

# Referentes

## Referente 01 — pneumOS

**pneumOS — The Knowledge of the Air is Open Source**

*pneumOS* es una instalación interactiva creada por Oriana Persico, definida como un órgano cibernético que respira con la ciudad y busca sensibilizar a sus habitantes sobre el bienestar del aire.

La instalación es animada por datos de calidad del aire de Rávena. Está compuesta por cinco membranas sonoras y una bolsa de respiración, que transforman los datos provenientes de estaciones de monitoreo en movimiento y sonido.

A partir de estos datos se genera una «gramática de la respiración»: cuando el aire se acerca a los estándares establecidos, la respiración es pausada y el sonido más limpio; a medida que aumenta la contaminación, la respiración se acelera y el sonido se vuelve más ruidoso.

De esta manera, la información sobre la calidad del aire se convierte en una experiencia perceptible, donde las personas pueden interpretar el estado del aire observando el comportamiento expresivo del órgano.

### Relevancia para el proyecto

Se rescata la traducción de datos ambientales en comportamientos físicos y expresivos, utilizando el movimiento como recurso para hacer perceptible un fenómeno invisible.

Este principio se incorpora en Morfologías Reactivas mediante la variación de la velocidad de movimiento de las piezas que componen la plataforma cinética.

![pneumOS - órgano cibernético](../imagenes/S01/pneumos-01.png)

![pneumOS - sistema respiratorio](../imagenes/S01/pneumos-02.png)

![pneumOS - interacción y comportamiento](../imagenes/S01/pneumos-04.png)

[Ver proyecto — pneumOS](https://www.he-r.it/project/pneumos/)



## Referente 02 — When Air Takes Shape

**When Air Takes Shape — ATTA Society**

*When Air Takes Shape* es una instalación interactiva de arte cinético que transforma datos de calidad del aire en tiempo real en movimientos físicos perceptibles.

La estructura modifica su forma mediante movimientos de expansión y contracción, generando una representación abstracta de los efectos de la contaminación atmosférica. La experiencia busca establecer una relación entre la respiración humana y el comportamiento de la instalación, permitiendo al público experimentar físicamente las variaciones del aire.

Además, incorpora una aplicación interactiva que permite a los visitantes controlar la instalación y acceder a información relacionada con la calidad del aire.

### Relevancia para el proyecto

Se rescata la utilización de datos atmosféricos como estímulos capaces de modificar el comportamiento de una estructura cinética, transformando información ambiental invisible en una experiencia física y perceptible.

El proyecto demuestra cómo el movimiento puede funcionar como un lenguaje expresivo para comunicar condiciones ambientales, incorporando una dimensión sensorial e interactiva que va más allá de la representación numérica.

**Registro visual del referente**

<img width="950" height="833" alt="image" src="https://github.com/user-attachments/assets/6d126144-a233-42c7-8a30-125c3e91f95c" />

[Ver proyecto — When Air Takes Shape / ATTA Society](https://www.attasociety.org/air)

## Variable

**Material particulado suspendido en el aire**

Se selecciona el aire como medio de exploración debido a que muchas de sus condiciones pueden variar sin ser directamente perceptibles.

El proyecto trabaja específicamente con la variación en la presencia de material particulado suspendido en el aire, detectado mediante un sensor óptico de partículas DSM501A.

Las lecturas del sensor se utilizan como estímulos capaces de modificar el comportamiento cinético del dispositivo.

## Hipótesis de solución

Una plataforma cinética modular y adaptable a distintos elementos intercambiables podría favorecer la exploración y expresión de fenómenos ambientales imperceptibles, permitiendo crear composiciones personalizadas.

## Objetivo del dispositivo

Traducir variaciones de material particulado suspendido en el aire en comportamientos cinéticos perceptibles, a través de una plataforma interactiva, modular, de bajo costo y código abierto, que permita crear y personalizar composiciones mediante la incorporación, intercambio y combinación de distintas morfologías.

---

# 02. Desarrollo conceptual del dispositivo

## Aproximación conceptual

La propuesta explora la posibilidad de traducir variaciones ambientales en comportamientos físicos perceptibles, utilizando el movimiento como medio de expresión de información que normalmente se representa mediante cifras o indicadores.

Se plantea el desarrollo de un sistema cinético modular, en el que distintas piezas y morfologías pueden combinarse para construir composiciones físicas variables.

De esta manera, el dispositivo busca establecer una relación entre las condiciones del entorno, el movimiento y la participación de las personas, permitiendo explorar distintas configuraciones y observar sus comportamientos.

## Propuesta de diseño

**Morfologías Reactivas** consiste en una plataforma cinética que incorpora un sistema de engranajes accionado por un motorreductor, cuya velocidad se modifica según las variaciones de material particulado detectadas en el entorno.

La plataforma incorpora pinzas flexibles de distintos tamaños que permiten sujetar e intercambiar elementos morfológicos, facilitando la creación de diferentes composiciones sobre una misma estructura mecánica.

El comportamiento cinético responde a las condiciones ambientales, mientras que la configuración formal depende de las decisiones del usuario.

## Principios de diseño

| Principio | Aplicación en el dispositivo |
| --- | --- |
| Sensibilidad ambiental | Detección de material particulado suspendido en el aire. |
| Expresión cinética | Variación de la velocidad de movimiento. |
| Modularidad | Incorporación de elementos intercambiables. |
| Personalización | Creación de composiciones propias. |
| Participación | Intervención directa del usuario. |
| Accesibilidad | Bajo costo y código abierto como criterios de desarrollo. |

## Relación entre entorno, dispositivo y usuario

```mermaid
flowchart TD
    A[Entorno] --> B[Variaciones ambientales]
    C[Usuario] --> D[Seleccion y combinacion de morfologias]
    B --> E[Plataforma cinetica modular]
    D --> E
    E --> F[Composicion morfologica reactiva]
```

---

# 03. Desarrollo del prototipo

## Prototipo 01 — Exploración electrónica y mecánica

### Hipótesis del prototipado

Se plantea una primera exploración funcional para comprobar la posibilidad de detectar variaciones de material particulado suspendido en el aire y traducirlas en respuestas mecánicas perceptibles.

**01. Sensado**

El sensor óptico de partículas DSM501A puede detectar variaciones de material particulado en el aire y utilizarlas como estímulos para un sistema reactivo.

**02. Traducción**

Las señales del sensor pueden procesarse mediante programación y traducirse en distintos movimientos mecánicos a través de un sistema motorizado.

**03. Expresión**

Los movimientos pueden evocar animacidad mediante gestos y comportamientos asociados a estados como la calma o la alerta, comunicando variaciones en las condiciones ambientales.

### Primer prototipo funcional

Se desarrolló un primer prototipo para comprobar la integración entre sensado ambiental, procesamiento electrónico y actuación mecánica.

El sistema incorporó un sensor óptico de partículas DSM501A, un Arduino Uno, un módulo MOSFET PWM SW-M221 y un motorreductor DC de 12 V y 30 RPM.

Como primera exploración física, se utilizó una bombilla con una flor en su extremo superior, conectada directamente al eje de salida del motorreductor. Esta configuración permitió observar cómo las variaciones de velocidad del motor se traducían en cambios en el movimiento de la flor, sin incorporar mecanismos adicionales de transmisión.

El Arduino se alimentaba mediante una conexión USB al computador, mientras que el motorreductor utilizaba una fuente externa de 12 V conectada mediante un adaptador jack DC.

El sistema fue programado en Arduino IDE mediante lenguaje C/C++, procesando las lecturas del sensor y regulando la velocidad del motor mediante señales PWM.

**Registro del primer prototipo**


https://github.com/user-attachments/assets/03cc99f5-0360-4580-ae13-e465e5d1ae8d



### Principio de funcionamiento

El sensor DSM501A registra variaciones en la presencia de partículas suspendidas en el aire. Las señales obtenidas son procesadas mediante Arduino, que asigna diferentes velocidades al motorreductor según los valores registrados.

Se establecieron inicialmente tres estados experimentales de funcionamiento:

| Estado | Índice experimental | Velocidad |
| --- | --- | --- |
| Tranquilo | Menor a 1.000 | PWM 30 |
| Alerta | 1.000–1.999 | PWM 100 |
| Agitado | 2.000 o más | PWM 255 |

La velocidad del motor constituye la primera variable de expresión física del sistema, permitiendo generar diferentes comportamientos a partir de las lecturas ambientales.

### Circuito electrónico inicial

El circuito integra el sensor DSM501A, Arduino Uno, un módulo MOSFET y el motorreductor.

El sensor se conecta al Arduino mediante alimentación de 5 V, GND y señal digital D8. Arduino procesa la información obtenida y genera una señal PWM desde el pin D3, utilizada para controlar la velocidad del motorreductor mediante el módulo MOSFET.

El motorreductor utiliza una fuente externa de 12 V DC, mientras que el Arduino se alimenta mediante una conexión USB al computador.

**Circuito esquemático del primer prototipo**

<img width="998" height="486" alt="Captura de pantalla 2026-11-30 013802" src="https://github.com/user-attachments/assets/e2d08ab7-f1d0-428c-a2f9-c5654543175b" />

### Programación inicial

El sistema fue programado en Arduino IDE mediante lenguaje C/C++. El código registra las señales del sensor DSM501A en intervalos de 10 segundos, calcula un índice experimental de partículas y asigna tres estados de funcionamiento al motorreductor mediante señales PWM.

Se incorporó además un impulso de arranque de PWM 50 durante 300 milisegundos, aplicado una sola vez antes de establecer la velocidad correspondiente a la primera lectura.

El siguiente código corresponde a la configuración utilizada en el primer prototipo, que se mantuvo durante las pruebas iniciales de la plataforma de engranajes del segundo prototipo.
```cpp

// 
const int sensorPolvo = 8;
const int motor = 3;

// Medicion cada 10 segundos
const unsigned long tiempoMuestra = 10000;

unsigned long inicio;
unsigned long tiempoLow = 0;

// Velocidades del motor
const int velocidadTranquilo = 30;
const int velocidadAlerta = 100;
const int velocidadAgitado = 255;

// Impulso de arranque
const int velocidadImpulso = 50;
const unsigned long duracionImpulso = 300;

bool motorArrancado = false;

void setup() {
  Serial.begin(9600);

  pinMode(sensorPolvo, INPUT);
  pinMode(motor, OUTPUT);

  // Motor detenido al inicio
  analogWrite(motor, 0);

  inicio = millis();

  Serial.println("ORGANISMO LOW TECH");
  Serial.println("Esperando primera medicion...");
}

void loop() {

  // 1. LEER SENSOR
  unsigned long duracion =
    pulseIn(sensorPolvo, LOW, 100000);

  if (duracion > 0) {
    tiempoLow += duracion;
  }

  // 2. CALCULAR PARTICULAS
  unsigned long ahora = millis();

  if (ahora - inicio >= tiempoMuestra) {

    unsigned long tiempoTranscurrido = ahora - inicio;

    float ratio =
      tiempoLow / (tiempoTranscurrido * 10.0);

    float particulas = 625.0 * ratio;

    if (particulas > 12500) {
      particulas = 12500;
    }

    Serial.println("------------------");
    Serial.print("Particulas: ");
    Serial.println(particulas, 0);

    // 3. DETERMINAR ESTADO
    int velocidadObjetivo;

    if (particulas < 1000) {
      velocidadObjetivo = velocidadTranquilo;
      Serial.println("TRANQUILO - PWM 30");
    }
    else if (particulas < 2000) {
      velocidadObjetivo = velocidadAlerta;
      Serial.println("ALERTA - PWM 100");
    }
    else {
      velocidadObjetivo = velocidadAgitado;
      Serial.println("AGITADO - PWM 255");
    }

    // 4. IMPULSO EN EL PRIMER ARRANQUE
    if (!motorArrancado) {

      Serial.println("IMPULSO DE ARRANQUE");

      analogWrite(motor, velocidadImpulso);
      delay(duracionImpulso);

      motorArrancado = true;
    }

    // 5. APLICAR VELOCIDAD
    analogWrite(motor, velocidadObjetivo);

    // 6. REINICIAR MEDICION
    tiempoLow = 0;
    inicio = millis();
  }
}

```


### Diagrama de flujo de programación

El diagrama representa la secuencia de funcionamiento del programa, desde la lectura del sensor DSM501A hasta la asignación de velocidades al motorreductor.

Las lecturas se procesan en intervalos de 10 segundos y se comparan con los umbrales establecidos para determinar tres estados de funcionamiento: tranquilo, alerta y agitado.

Esta lógica de programación se mantuvo durante el desarrollo del segundo prototipo.

**Diagrama de flujo del sistema**

<img width="375" height="741" alt="image" src="https://github.com/user-attachments/assets/bf106fb2-06ab-4286-aa0d-33fd742da8c1" />



### Pruebas y observaciones

Se realizaron pruebas para evaluar el funcionamiento de los componentes y ajustar los parámetros de respuesta del sistema.

**01. Detección de partículas**

Se realizaron pruebas del sensor DSM501A en condiciones ambientales habituales de interior y ante la presencia de humo, observando variaciones en las lecturas obtenidas.

**02. Control de movimiento**

Se comprobó la integración entre Arduino, MOSFET y motorreductor, logrando modificar la velocidad de giro mediante señales PWM.

**03. Calibración del comportamiento**

Se experimentó con diferentes velocidades hasta definir tres estados: tranquilo (PWM 30), alerta (PWM 100) y agitado (PWM 255).

**04. Tiempo de respuesta**

Se probaron ventanas de medición de 3, 6 y 10 segundos. La medición de 10 segundos presentó un comportamiento más estable, reduciendo las activaciones ante pequeñas variaciones del entorno.

### Resultados y proyección

El primer prototipo permitió comprobar la integración entre sensor, procesamiento y actuación mecánica, estableciendo una relación funcional entre las lecturas ambientales y la velocidad del motor.

A partir de esta exploración, se planteó investigar mecanismos capaces de transformar el giro de un único motor en movimientos múltiples y articulados, ampliando las posibilidades expresivas del sistema.

Se consideraron alternativas de transmisión mecánica y técnicas de fabricación accesibles, incluyendo la impresión 3D, como punto de partida para continuar el desarrollo del dispositivo.

## Prototipo 02 — Primera plataforma cinética

### Objetivo del prototipado

Desarrollar una plataforma mecánica capaz de distribuir el movimiento de un único motorreductor hacia múltiples puntos de rotación mediante un sistema de engranajes.

Esta etapa busca ampliar las posibilidades de movimiento del dispositivo, integrando un mecanismo de transmisión en una estructura común que permita incorporar diferentes elementos morfológicos.

### Desarrollo del sistema mecánico

Se diseñó y fabricó mediante impresión 3D una primera plataforma circular, compuesta por una base inferior, una estructura de soporte de ejes y un sistema de engranajes.

La estructura de soporte incorpora ejes verticales distribuidos en posiciones específicas, sobre los cuales se instalan los engranajes. Estos se conectan entre sí mediante el contacto de sus dientes, permitiendo transmitir el movimiento generado por el motorreductor central hacia los demás componentes.

Esta configuración permitió desarrollar una primera versión integrada de la plataforma, con múltiples puntos de rotación sobre los cuales incorporar elementos morfológicos intercambiables.

**Registro de componentes y montaje**

<img width="998" height="1575" alt="6d19ee41-3c09-44c7-a351-43fea0fec16f" src="https://github.com/user-attachments/assets/7633e2a5-5f0e-4ee8-9561-67a4da825503" />
**Registro de funcionamiento**



https://github.com/user-attachments/assets/dbb8ce44-fac3-4282-aad9-d8100e85785d


### Integración electrónica y programación

Se mantuvo el sistema electrónico y la programación desarrollados en el primer prototipo, utilizando el sensor DSM501A, Arduino Uno, un módulo MOSFET y un motorreductor DC de 12 V y 30 RPM.

El código continuó utilizando intervalos de medición de 10 segundos y tres estados de funcionamiento, asociados a los valores PWM 30, 100 y 255.

La principal modificación correspondió al sistema de actuación mecánica: en lugar de accionar directamente un único elemento físico, el motorreductor transmitía su movimiento a un conjunto de engranajes.

De esta manera, se buscó comprobar la capacidad del motor para accionar múltiples elementos a partir de una misma señal de control.

### Pruebas y observaciones

Se realizaron pruebas de funcionamiento del sistema mecánico, evaluando la rotación de los engranajes y su comportamiento al incorporar elementos morfológicos.

Durante estas pruebas se identificaron dificultades relacionadas con la estabilidad del mecanismo y el arranque del motorreductor.

**01. Inestabilidad de los engranajes**

Al incorporar elementos morfológicos sobre los engranajes, se observó una inclinación y balanceo de las piezas respecto a sus ejes de rotación.

Esta dificultad se relacionó con la holgura existente entre los ejes y los orificios de los engranajes, además de la reducida longitud de contacto entre ambos componentes.

La incorporación de peso sobre los engranajes hizo más evidente esta inestabilidad, afectando la posición de las piezas y su capacidad para sostener elementos adicionales.

**02. Dificultad de arranque del motor**

Durante las pruebas se observó que el motorreductor presentaba dificultades para iniciar el movimiento del conjunto, especialmente al utilizar valores PWM bajos.

Se considera que esta dificultad podría estar relacionada con el aumento de la carga mecánica respecto al primer prototipo, debido a la incorporación de múltiples engranajes, el rozamiento entre componentes y la resistencia asociada al movimiento del sistema.

**03. Sistema de sujeción**

Se identificaron dificultades en el sistema de encaje hexagonal utilizado para incorporar los elementos morfológicos.

La superficie de agarre de las uniones resultó insuficiente para mantener estables algunas piezas al incorporar peso, evidenciando la necesidad de mejorar sus dimensiones.

### Resultados y decisiones de diseño

El segundo prototipo permitió desarrollar una primera plataforma cinética integrada, basada en la transmisión del movimiento mediante un sistema de engranajes.

Las pruebas evidenciaron que, además de lograr la rotación de las piezas, era necesario considerar la estabilidad de los ejes, el peso de los elementos incorporados y la resistencia mecánica del conjunto.

A partir de estas observaciones, se establecieron las siguientes decisiones de diseño:

- Aumentar la longitud y el diámetro de los ejes de soporte para mejorar su estabilidad.
- Incorporar bujes impresos en 3D para aumentar la superficie de contacto entre los ejes y los engranajes.
- Ampliar la superficie de encaje hexagonal del sistema de sujeción para mejorar la estabilidad de los elementos incorporados.
- Evaluar los parámetros de accionamiento del motorreductor para facilitar el arranque del conjunto mecánico.

Estas decisiones dieron paso a una nueva etapa de prototipado, centrada en optimizar la estabilidad y las uniones de la plataforma, conservando su mecanismo principal de transmisión.


## Prototipo 03 — Optimización de la plataforma modular

### Objetivo del prototipado

Optimizar la estabilidad mecánica y los sistemas de sujeción de la plataforma cinética, a partir de las dificultades identificadas durante las pruebas del prototipo anterior.

Esta etapa busca mejorar el funcionamiento del mecanismo al incorporar elementos morfológicos, manteniendo la estructura general y el sistema de transmisión mediante engranajes.

### Rediseño del sistema mecánico

Se realizaron modificaciones en los componentes de soporte y unión de la plataforma, conservando su estructura circular y el sistema de engranajes accionado por un motorreductor DC de 12 V y 30 RPM.

Las principales modificaciones se concentraron en los ejes de rotación, la incorporación de bujes y el sistema de encaje de los elementos intercambiables.

**01. Ajuste de los ejes de soporte**

Se modificaron las dimensiones de los ejes verticales que sostienen los engranajes, aumentando su longitud y ajustando su diámetro para mejorar la estabilidad del conjunto.

**02. Incorporación de bujes**

Se diseñaron y fabricaron bujes mediante impresión 3D, con el propósito de aumentar la superficie de contacto entre los ejes y los engranajes.

Esta modificación busca reducir la inclinación y el balanceo observados al incorporar elementos sobre los puntos de rotación.

El uso de piezas complementarias permitió conservar los engranajes previamente fabricados, evitando la necesidad de imprimir nuevamente el conjunto completo.

<img width="848" height="511" alt="image" src="https://github.com/user-attachments/assets/8a283cc7-caba-4894-a3e9-f9c1c147b4e3" />


### Rediseño del sistema de sujeción

Se realizaron ajustes en el sistema de encaje hexagonal utilizado para incorporar los elementos morfológicos intercambiables.

En el prototipo anterior, la superficie de agarre del encaje resultaba insuficiente para sostener de manera estable algunos elementos, especialmente al incorporar mayor peso.

Para mejorar esta unión, se diseñó una pieza complementaria impresa en 3D que amplía la zona de encaje hexagonal sin modificar el principio de sujeción original.

Esta pieza fue fijada sobre los engranajes existentes mediante adhesivo de cianoacrilato, permitiendo reutilizar los componentes ya fabricados.

Paralelamente, se aumentó la superficie de apoyo de la base hexagonal de los ganchos para mejorar su estabilidad.

Se mantuvo el sistema de pinzas flexibles de distintos tamaños, que permite incorporar, retirar e intercambiar elementos morfológicos sobre la plataforma.

<img width="485" height="593" alt="SISTEMA" src="https://github.com/user-attachments/assets/900da0da-e2b6-4514-8350-38be61154023" />


### Integración de la plataforma

La plataforma mantiene una estructura compuesta por una base inferior, una estructura de soporte de ejes, un sistema de engranajes y una cubierta superior.

Sobre los engranajes se incorporan los elementos de sujeción, permitiendo configurar distintas composiciones morfológicas a partir de una misma estructura mecánica.

**Componentes estructurales**

| Componente | Función |
| --- | --- |
| Base inferior | Soporte principal del dispositivo. |
| Estructura de soporte | Posicionamiento de los ejes de rotación. |
| Sistema de engranajes | Transmisión y distribución del movimiento. |
| Bujes | Aumento de la superficie de contacto entre ejes y engranajes. |
| Cubierta superior | Integración y protección del mecanismo. |
| Piezas de encaje hexagonal | Ampliación de la superficie de unión para los ganchos. |
| Pinzas y ganchos | Sujeción de elementos morfológicos intercambiables. |
| Módulos morfológicos | Elementos que conforman las composiciones físicas. |

**Registro del despiece del prototipo 03**

<img width="390" height="776" alt="Captura de pantalla 2026-11-26 085410" src="https://github.com/user-attachments/assets/aa3985f1-b412-4939-a3b7-e0f2c852271c" />

### Desarrollo de las morfologías

A partir de la plataforma mecánica, se desarrolló una serie de elementos morfológicos orientados a construir un pequeño ecosistema cinético.

La intención fue explorar una composición que remitiera a un entorno natural en miniatura, integrando formas orgánicas, alturas diversas, texturas blandas y elementos de apariencia vegetal o floral.

Como referencia visual, se consideraron imágenes de flores, estructuras botánicas y representaciones estilizadas de la naturaleza, buscando construir un lenguaje formal que evocara un paisaje vivo, artificial y sensible al movimiento.

Para la construcción de estas morfologías se utilizaron materiales cotidianos y de bajo costo, como flores sintéticas, esferas de plumavit, algodón, limpiapipas y otros elementos prefabricados.

Las piezas fueron intervenidas mediante cortes, ensamblajes y modificaciones manuales, además de aplicaciones de color con marcadores y pintura en aerosol.

A partir de estos materiales se desarrollaron composiciones abstractas de inspiración orgánica, explorando distintas combinaciones de volumen, textura, color y proporción.

La incorporación de estas morfologías sobre la plataforma permitió explorar cómo sus características físicas y su distribución influyen en el movimiento y en la percepción visual del conjunto.

**Registro de exploración morfológica**

<img width="621" height="598" alt="image" src="https://github.com/user-attachments/assets/7db3646e-7ded-472f-97cf-9afdcaef36b5" />

### Concepto formal — Mini ecosistema cinético

La composición se plantea como un pequeño ecosistema artificial, en el que distintas morfologías de inspiración orgánica conviven sobre una misma plataforma mecánica.

La propuesta retoma características visuales del mundo natural, como la diversidad de formas, alturas, texturas y relaciones entre elementos, reinterpretándolas mediante materiales sintéticos y formas intervenidas.

Se busca construir un paisaje en miniatura que evoque un entorno vivo, donde el movimiento de las piezas contribuya a generar una percepción de actividad y transformación.

Este concepto permite relacionar el funcionamiento cinético del dispositivo con una composición visual que remite a fenómenos y organismos presentes en la naturaleza.

### Sistema electrónico y alimentación

Se mantuvo el sistema de sensado y control utilizado en los prototipos anteriores, integrado por el sensor DSM501A, Arduino Uno, un módulo MOSFET y el motorreductor de 12 V.

La principal modificación electrónica de esta etapa correspondió al sistema de alimentación, con el propósito de permitir el funcionamiento del dispositivo sin depender de la conexión USB al computador.

Para ello, se incorporó un módulo reductor de voltaje LM2596, que recibe alimentación de 12 V desde la fuente externa y entrega una salida regulada de 5 V para el Arduino y el sensor.

De esta manera, se plantea una configuración alimentada desde una fuente externa común, manteniendo los voltajes requeridos por los distintos componentes.

**Componentes electrónicos**

| Componente | Función |
| --- | --- |
| Sensor DSM501A | Detección óptica de partículas suspendidas en el aire. |
| Arduino Uno | Procesamiento de lecturas y control del sistema. |
| Módulo MOSFET PWM SW-M221 | Control del motor mediante señales PWM. |
| Motorreductor DC 12 V / 30 RPM | Accionamiento del sistema de engranajes. |
| Fuente de alimentación 12 V DC | Alimentación externa del dispositivo. |
| Adaptador jack DC | Conexión de la fuente de alimentación. |
| Módulo LM2596 | Reducción del voltaje de 12 V a 5 V. |

### Circuito electrónico final

Se incorporó un módulo LM2596 para reducir la tensión de la fuente principal de 12 V a una salida de 5 V destinada a la alimentación del sistema de control.

El motorreductor mantiene una alimentación de 12 V, regulada mediante el módulo MOSFET a partir de la señal PWM generada por Arduino.

Los componentes electrónicos comparten una referencia común de GND, permitiendo integrar el sensado ambiental, el procesamiento y el accionamiento del motor.

Esta modificación permite prescindir de la conexión USB al computador durante el funcionamiento del dispositivo, manteniendo la alimentación mediante una fuente externa conectada a la red eléctrica.

**Esquema del circuito electrónico final**

<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/51d9ef7a-6578-4cd9-bf2e-e0298e65ea2d" />

### Principio de funcionamiento

El dispositivo establece una relación entre las variaciones de material particulado suspendido en el aire y el movimiento de las composiciones morfológicas.

El sensor DSM501A registra las variaciones ambientales mediante una señal digital, cuya duración de pulsos LOW es procesada por Arduino.

A partir de esta información se calcula un índice experimental de partículas, utilizado para determinar un estado de funcionamiento y asignar una velocidad al motorreductor mediante señales PWM.

El movimiento generado por el motor se transmite a través del sistema de engranajes, accionando los elementos morfológicos incorporados sobre la plataforma.

El sistema conserva el principio de funcionamiento de las etapas anteriores, incorporando mejoras mecánicas y una nueva configuración de alimentación.


### Ajuste del comportamiento cinético

Durante las pruebas del sistema se modificó la relación entre las lecturas ambientales y la velocidad de movimiento.

En las primeras versiones, un aumento en el índice experimental de partículas producía un incremento en la velocidad del motor. Posteriormente, se invirtió esta relación para establecer un comportamiento expresivo asociado a la vitalidad del ecosistema artificial.

De esta manera, las lecturas más bajas se traducen en movimientos rápidos, mientras que las lecturas más altas generan movimientos progresivamente más lentos.

| Presencia de partículas | Índice experimental | PWM | Comportamiento |
| --- | --- | --- | --- |
| Baja | 0–999 | 255 | Movimiento rápido y vital |
| Media | 1.000–1.999 | 100 | Movimiento moderado |
| Alta | 2.000–12.500 | 30 | Movimiento lento y debilitado |

Estos valores corresponden a umbrales experimentales del prototipo y no representan categorías oficiales de calidad del aire.

**Secuencia de funcionamiento**

| Etapa | Descripción |
| --- | --- |
| 01. Fenómeno | Material particulado suspendido en el aire. |
| 02. Variable | Variación en la presencia de partículas. |
| 03. Sensor | Sensor óptico DSM501A. |
| 04. Dato | Señal digital: duración de los pulsos LOW. |
| 05. Procesamiento | Arduino Uno: cálculo del índice y asignación de estados. |
| 06. Actuación | Motorreductor y sistema de engranajes. |
| 07. Respuesta | Movimiento de las morfologías. |

**Diagrama de funcionamiento del sistema**

```mermaid
flowchart TD
    A[Material particulado en el aire] --> B[Sensor DSM501A]
    B --> C[Lectura de pulsos LOW]
    C --> D[Procesamiento Arduino UNO]
    D --> E[Regulacion PWM]
    E --> F[Motorreductor]
    F --> G[Sistema de engranajes]
    G --> H[Movimiento de las morfologias]
```
### Montaje integrado del sistema

La integración final del prototipo considera la disposición conjunta de los componentes electrónicos, el sistema mecánico y la carcasa, permitiendo observar cómo se articulan las distintas capas del dispositivo en una misma estructura.

**Vista interior del prototipo**
<img width="1086" height="1448" alt="image" src="https://github.com/user-attachments/assets/80db349a-abae-41b2-b863-a654d35e012a" />

<img width="1086" height="1448" alt="image" src="https://github.com/user-attachments/assets/2acc6e2f-c0d6-448f-85ba-c78e55723033" />

### Registro del prototipo final

El prototipo final integra una plataforma mecánica de engranajes y un conjunto de elementos morfológicos intercambiables, configurados como un pequeño ecosistema artificial en movimiento.

**Fotografía del prototipo final**

<img width="1302" height="1208" alt="image" src="https://github.com/user-attachments/assets/0b9c6ce3-1189-4058-8aa8-d0a620441f23" />


<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/6684bc3a-8256-4994-b882-2d78b8c58ae5" />

**Video — Funcionamiento del prototipo 03**


https://github.com/user-attachments/assets/6f3b4661-bf3d-4741-9318-85e1b6fd31fc


### Resultados de la etapa

El desarrollo del tercer prototipo permitió incorporar ajustes en la estabilidad mecánica, la configuración de las uniones y la alimentación electrónica del sistema.

El rediseño de los ejes, la incorporación de bujes y la ampliación de los encajes hexagonales constituyen mejoras orientadas a reducir el balanceo de los engranajes y facilitar la incorporación de elementos intercambiables.

La exploración formal y material permitió desarrollar un conjunto de morfologías que, al combinarse, conforman un pequeño ecosistema artificial de inspiración orgánica.

De esta manera, el prototipo integra sensado ambiental, procesamiento electrónico, transmisión mecánica y configuración morfológica en una plataforma cinética modular, permitiendo explorar distintas composiciones y comportamientos a partir de una misma estructura.


# 04. Interacción con el usuario

La interacción con el dispositivo se plantea como una experiencia abierta de creación, experimentación y composición morfológica.

El usuario puede seleccionar elementos existentes o desarrollar sus propias morfologías de manera autónoma, utilizando materiales cotidianos y explorando diferentes formas, texturas, tamaños y combinaciones.

Posteriormente, estos elementos pueden incorporarse a la plataforma mediante un sistema de sujeción intercambiable, permitiendo construir distintas composiciones sobre una misma estructura mecánica.

De esta manera, el usuario participa tanto en la creación de los elementos como en la configuración visual del dispositivo, mientras que las condiciones ambientales determinan el comportamiento cinético del conjunto.

## Secuencia de interacción

La experiencia contempla distintas posibilidades de participación:

**01. Crear o seleccionar**

El usuario puede elaborar sus propias morfologías mediante la experimentación con materiales accesibles, o seleccionar elementos previamente construidos.

**02. Incorporar**

Las piezas se insertan sobre la plataforma mediante los sistemas de sujeción intercambiables.

**03. Componer**

El usuario organiza y combina los elementos, explorando diferentes configuraciones, alturas, formas y materialidades.

**04. Observar**

La composición adquiere movimiento mediante el sistema de engranajes, cuyo comportamiento responde a las variaciones ambientales registradas.

**05. Reconfigurar**

Los elementos pueden retirarse, intercambiarse o modificarse, permitiendo desarrollar nuevas composiciones y continuar experimentando.

## Diagrama de interacción

```mermaid
flowchart TD
    A[Usuario] --> B{Forma de participación}
    B --> C[Crear morfologías propias]
    B --> D[Seleccionar elementos existentes]
    C --> E[Incorporar a la plataforma]
    D --> E
    E --> F[Combinar y componer]
    F --> G[Observar comportamiento cinético]
    G --> H[Modificar o reconfigurar]
    H --> B
```

## Modularidad y creación autónoma

La modularidad permite que una misma plataforma mecánica admita diferentes configuraciones, sin requerir modificaciones en su mecanismo principal.

El sistema de sujeción busca facilitar la incorporación de elementos de distintas procedencias, incluyendo piezas elaboradas por los propios usuarios.

De esta manera, la plataforma funciona como una base abierta de experimentación, donde cada persona puede explorar sus propias posibilidades creativas y desarrollar composiciones únicas.

La experiencia no se limita a observar un dispositivo en movimiento, sino que incorpora la creación y transformación de los elementos que lo componen, estableciendo una relación entre la intervención personal, el comportamiento físico y las condiciones del entorno.

**Registro de interacción**

<img width="1086" height="427" alt="image" src="https://github.com/user-attachments/assets/5fcec8e6-bcdf-43d3-955a-e56c36c66e57" />


---

# 05. Resultados y evaluación del proyecto

## Resultados obtenidos

El desarrollo de Morfologías Reactivas permitió integrar un sistema de detección ambiental, procesamiento electrónico y transmisión mecánica en una plataforma cinética modular.

A través de tres etapas de prototipado, se exploró la traducción de variaciones ambientales en movimiento, el desarrollo de una plataforma de engranajes y la optimización de sus componentes mecánicos.

La incorporación de bujes, el rediseño de los ejes y las mejoras en los sistemas de sujeción permitieron abordar las dificultades identificadas durante las pruebas.

Paralelamente, la exploración con materiales cotidianos permitió desarrollar un conjunto de morfologías de inspiración orgánica, configuradas como un pequeño ecosistema artificial en movimiento.

## Evaluación del proceso

El proceso evidenció la importancia de considerar las condiciones reales de funcionamiento de un mecanismo, especialmente cuando se incorporan elementos que modifican la carga y distribución del peso.

Las pruebas también permitieron comprender la relación entre las decisiones técnicas y la expresión física del dispositivo, donde aspectos como la velocidad, la estabilidad y la configuración morfológica influyen en el comportamiento observable.

Desde la dimensión participativa, la plataforma propone un sistema abierto que permite tanto seleccionar elementos existentes como crear nuevas morfologías de manera autónoma.

## Limitaciones y proyecciones

Si bien el prototipo permitió explorar la integración de los distintos sistemas, se identifican oportunidades para continuar su desarrollo:

- Optimizar el arranque del motorreductor frente a diferentes cargas mecánicas.
- Continuar evaluando la estabilidad de engranajes y elementos de sujeción.
- Ampliar las posibilidades de creación morfológica mediante nuevas materialidades y técnicas.
- Profundizar en la calibración del sensor y los umbrales experimentales.
- Evaluar la experiencia de interacción con usuarios en contextos expositivos y culturales.

## Conclusión

Morfologías Reactivas explora la posibilidad de hacer perceptibles fenómenos ambientales mediante comportamientos físicos y experiencias participativas.

La plataforma integra sensado ambiental, movimiento mecánico y creación morfológica, permitiendo construir distintas composiciones sobre una misma estructura.

El proyecto propone una aproximación a la información ambiental desde la experimentación y la interacción, donde las personas no solo observan un sistema reactivo, sino que también pueden participar en la creación de las formas que lo componen.

