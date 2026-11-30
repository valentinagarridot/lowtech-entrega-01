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
const int sensorPolvo = 8;
const int motor = 3;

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

## Sistema mecánico

El prototipo está compuesto por una plataforma circular que contiene un sistema de engranajes accionado por un motorreductor DC de 12 V y 30 RPM.

El sistema permite transmitir el movimiento hacia distintos puntos de la plataforma, generando una base mecánica común para las morfologías intercambiables.

La velocidad de rotación del mecanismo es regulada electrónicamente según las lecturas del sensor de partículas.

### Componentes estructurales

- Base inferior.
- Estructura de soporte de engranajes.
- Sistema de engranajes.
- Cubierta superior.
- Pinzas flexibles.
- Módulos morfológicos intercambiables.

## Sistema de sujeción

Se incorporan pinzas flexibles de distintos tamaños como sistema de unión entre la plataforma cinética y los elementos morfológicos.

Su función es permitir la incorporación, extracción y sustitución de distintas piezas, favoreciendo la personalización del dispositivo sin modificar su estructura mecánica principal.

El diseño de las pinzas continúa en proceso de ajuste.

## Sistema electrónico

El sistema electrónico permite detectar las variaciones de material particulado, procesar las lecturas obtenidas y regular la velocidad del motorreductor mediante una señal PWM.

### Componentes electrónicos

| Componente | Función |
| --- | --- |
| Sensor DSM501A | Detección óptica de partículas suspendidas en el aire. |
| Arduino UNO | Procesamiento de datos y control del sistema. |
| Módulo MOSFET PWM SW-M221 | Control de la alimentación del motor mediante PWM. |
| Motorreductor DC 12 V / 30 RPM | Accionamiento del sistema de engranajes. |
| Fuente de alimentación 12 V DC | Alimentación del motor. |
| Adaptador jack DC | Conexión de la fuente de alimentación. |

## Principio de funcionamiento

El sensor DSM501A detecta la presencia de partículas suspendidas en el aire y entrega una señal digital cuya duración de pulsos LOW es registrada por Arduino.

A partir de esta información se calcula un índice experimental de partículas, que permite establecer distintos estados de funcionamiento.

Arduino asigna a cada estado un valor PWM, regulando mediante el módulo MOSFET la velocidad del motorreductor y, consecuentemente, el movimiento de las morfologías.

### Secuencia de funcionamiento

| Etapa | Descripción |
| --- | --- |
| 01. Fenómeno | Material particulado suspendido en el aire. |
| 02. Variable | Variación en la presencia de partículas. |
| 03. Sensor | Sensor óptico DSM501A. |
| 04. Dato | Señal digital: duración de los pulsos LOW. |
| 05. Procesamiento | Arduino UNO: cálculo del índice y asignación de estados. |
| 06. Actuación | Motorreductor y sistema de engranajes. |
| 07. Respuesta | Movimiento de las morfologías. |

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

## Circuito esquemático

El circuito integra el sensor DSM501A, Arduino UNO, el módulo MOSFET y el motorreductor.

El sensor se conecta a Arduino para registrar las lecturas ambientales. Arduino procesa la información y genera una señal PWM mediante el pin D3, que es recibida por el módulo MOSFET para controlar el motorreductor.

El motor cuenta con una fuente de alimentación externa de 12 V DC.

### Conexiones principales

| Elemento | Conexión |
| --- | --- |
| Sensor DSM501A | Alimentación de 5 V, GND y señal digital D8. |
| Arduino UNO | Procesamiento de señal y salida PWM D3. |
| Módulo MOSFET | Señal PWM, GND y alimentación externa. |
| Motorreductor | Salida del módulo MOSFET. |
| Fuente de alimentación | 12 V DC. |

---

# 04. Programación y comportamiento cinético

## Procesamiento de datos

El programa registra la duración de los pulsos LOW provenientes del sensor DSM501A durante intervalos de 10 segundos.

Una vez transcurrido este periodo, se calcula la proporción de tiempo en estado LOW y se obtiene un índice experimental de partículas.

Según el resultado, Arduino establece uno de tres estados de funcionamiento y asigna un valor PWM para controlar la velocidad del motor.

## Estados del dispositivo

Se establece una relación inversa entre el índice experimental de partículas y la intensidad del movimiento cinético.

Una menor presencia de partículas se asocia a un movimiento rápido y vital, mientras que un aumento en el índice genera un movimiento progresivamente más lento y debilitado.

| Presencia de partículas | Índice experimental | PWM | Comportamiento |
| --- | --- | --- | --- |
| 🟢 Baja | 0–999 | 255 | Movimiento rápido y vital. |
| 🟡 Media | 1.000–1.999 | 100 | Movimiento moderado. |
| 🔴 Alta | 2.000–12.500 | 30 | Movimiento lento y debilitado. |

Los valores establecidos corresponden a umbrales experimentales de funcionamiento del prototipo y se encuentran en proceso de calibración. No corresponden a mediciones calibradas de concentración de material particulado ni a categorías oficiales de calidad del aire.

## Diagrama de flujo de programación

```mermaid
flowchart TD
    A[Inicio] --> B[Configurar pines y comunicacion serial]
    B --> C[Motor detenido PWM 0]
    C --> D[Leer senal LOW del sensor DSM501A]
    D --> E[Acumular duracion LOW]
    E --> F{Han transcurrido 10 segundos?}
    F -->|No| D
    F -->|Si| G[Calcular ratio LOW e indice experimental]
    G --> H[Mostrar lectura en monitor serial]
    H --> I{Indice menor que 1000?}
    I -->|Si| J[Presencia baja - PWM 255]
    I -->|No| K{Indice menor que 2000?}
    K -->|Si| L[Presencia media - PWM 100]
    K -->|No| M[Presencia alta - PWM 30]
    J --> N{Primer arranque?}
    L --> N
    M --> N
    N -->|Si| O[Impulso PWM 50 durante 0.3 segundos]
    N -->|No| P[Aplicar PWM objetivo]
    O --> P
    P --> Q[Reiniciar acumulador y ventana de medicion]
    Q --> D
```

## Lenguaje cinético

La velocidad de movimiento constituye el principal recurso expresivo del dispositivo.

Se explora la percepción de vitalidad mediante distintas intensidades de movimiento, estableciendo una relación entre las variaciones ambientales y el comportamiento físico de las morfologías.

La disminución de la velocidad busca representar un estado de debilitamiento, mientras que un movimiento más rápido se vincula con una mayor percepción de vitalidad.

| Estado | Intención expresiva |
| --- | --- |
| Movimiento rápido | Vitalidad. |
| Movimiento moderado | Estado intermedio. |
| Movimiento lento | Debilitamiento. |

---

# 05. Interacción con el usuario

La interacción se desarrolla mediante la incorporación y combinación de módulos morfológicos sobre la plataforma cinética.

El usuario puede intervenir en la configuración formal del dispositivo, mientras que las condiciones ambientales determinan su comportamiento cinético.

Esta relación permite generar distintas composiciones a partir de una misma plataforma, favoreciendo la exploración formal y la creación colectiva.

## Secuencia de interacción

1. Seleccionar los elementos morfológicos.
2. Incorporar las piezas mediante las pinzas flexibles.
3. Combinar los elementos para crear una composición personalizada.
4. Observar su comportamiento cinético.
5. Explorar nuevas configuraciones mediante el intercambio de piezas.

```mermaid
flowchart LR
    A[Seleccionar] --> B[Insertar]
    B --> C[Combinar]
    C --> D[Observar]
    D --> A
```

## Modularidad y personalización

La modularidad permite que una misma plataforma mecánica admita diferentes configuraciones morfológicas.

La incorporación de piezas intercambiables abre la posibilidad de explorar distintas formas, tamaños, materialidades y composiciones, ampliando las alternativas expresivas del dispositivo.

El sistema de sujeción busca facilitar estas transformaciones sin requerir modificaciones en el mecanismo principal.

---

# 06. Resultados y evaluación del prototipo

## Resultados obtenidos

Se obtuvo un sistema de engranajes funcional, capaz de operar a distintas velocidades de giro mediante el control PWM del motorreductor.

El prototipo permite explorar la traducción de las lecturas ambientales en comportamientos cinéticos diferenciados.

Actualmente, el sistema se encuentra en proceso de calibración y ajuste de sus componentes mecánicos.

## Problemas encontrados

### Dificultad de arranque a baja velocidad

El motor presenta dificultades para iniciar el movimiento del sistema de engranajes cuando se utilizan valores PWM bajos.

Como parte de la estrategia de programación, se incorpora un impulso inicial de PWM 50 durante 0,3 segundos antes de aplicar el valor correspondiente al estado detectado.

### Inestabilidad del sistema de engranajes

Se identifican problemas de estabilidad en el mecanismo, por lo que se requiere revisar el diseño de la estructura de soporte y la carcasa.

### Sistema de sujeción

Las pinzas flexibles requieren ajustes para optimizar la incorporación y sujeción de los módulos morfológicos intercambiables.

## Evaluación y aspectos por mejorar

| Problema encontrado | Acción pendiente |
| --- | --- |
| Dificultad de arranque a baja velocidad. | Calibrar valores PWM e impulso de arranque. |
| Inestabilidad de engranajes. | Rediseñar carcasa y estructura de soporte. |
| Ajustes en las pinzas flexibles. | Optimizar el sistema de sujeción. |
| Desarrollo de composiciones morfológicas. | Crear módulos intercambiables para demostración. |

## Próximas etapas

- [ ] Calibrar las velocidades de funcionamiento.
- [ ] Ajustar los umbrales del índice experimental de partículas.
- [ ] Evaluar el impulso de arranque del motor.
- [ ] Rediseñar la carcasa.
- [ ] Optimizar la estructura de soporte de engranajes.
- [ ] Ajustar el diseño de las pinzas flexibles.
- [ ] Crear módulos morfológicos para demostración.

---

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


https://github.com/user-attachments/assets/8411e6d5-a68f-4279-90c9-47231609b93f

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




