
# Morfologías Reactivas

### Plataforma modular de creación cinética sensible al entorno

**Curso:** Dispositivos Low-Tech e Interfaces Interactivas  
**Equipo:** 3  
**Estudiante:** Valentina Garrido Torres  
**Problemática:** Percepción de fenómenos ambientales imperceptibles

---
<img width="1200" height="1600" alt="2c800804-587a-4932-9059-ac293b9cb87e" src="https://github.com/user-attachments/assets/c8db39da-0761-432f-9dcb-a144732a3344" />


## Descripción

**Morfologías Reactivas** es una plataforma cinética modular que explora cómo las variaciones ambientales imperceptibles pueden traducirse en comportamientos físicos observables.

El dispositivo utiliza un sensor de partículas suspendidas en el aire, un sistema de procesamiento electrónico y un mecanismo de engranajes que modifica su velocidad de movimiento según las condiciones detectadas.

A través de un sistema de piezas intercambiables, las personas pueden seleccionar, combinar o crear autónomamente distintas morfologías utilizando materiales cotidianos, construyendo composiciones propias sobre una misma plataforma.

La propuesta explora la creación de pequeños ecosistemas artificiales en movimiento, vinculando información ambiental, experimentación material y participación activa.

## Equipo

| Integrante |
| --- |
| Valentina Garrido Torres |
![Foto del equipo](imagenes/S01/ValentinaG)


## Desafío o problemática

Diversas condiciones ambientales se encuentran en constante transformación, pero muchas de sus variaciones no pueden percibirse directamente mediante nuestros sentidos.

Para comprenderlas recurrimos habitualmente a instrumentos de medición y representaciones como cifras, gráficos o indicadores, generando una distancia entre los fenómenos que ocurren en el entorno y nuestra experiencia directa de ellos.

Desde esta problemática surge la oportunidad de explorar otras formas de representación ambiental, utilizando el movimiento y la interacción física como recursos para hacer perceptibles estas variaciones.

**Desafío de diseño:** ¿Cómo hacer perceptible un fenómeno ambiental mediante el movimiento y la interacción con un objeto físico?

## Objetivo

Desarrollar una plataforma cinética modular, interactiva, de bajo costo y código abierto, capaz de traducir variaciones de material particulado suspendido en el aire en comportamientos físicos perceptibles, permitiendo la creación y configuración de distintas composiciones morfológicas.

### Objetivo SMART

**S — Específico:** Desarrollar una plataforma cinética modular que detecte variaciones de material particulado y las traduzca en cambios de velocidad de movimiento, incorporando elementos morfológicos intercambiables.

**M — Medible:** Construir un prototipo funcional capaz de registrar una variable ambiental, generar al menos tres estados de movimiento diferenciados y permitir la incorporación e intercambio de elementos morfológicos.

**A — Alcanzable:** Utilizar componentes electrónicos accesibles, un mecanismo de engranajes fabricado mediante impresión 3D y materiales cotidianos para la construcción de las morfologías.

**R — Relevante:** Explorar formas alternativas de representar fenómenos ambientales imperceptibles, vinculando información del entorno, movimiento físico y participación de las personas.

**T — Temporal:** Desarrollar, prototipar y evaluar el sistema durante el semestre académico.

## Usuarios y contexto

El proyecto se dirige a un público general, sin requerir conocimientos especializados sobre medición ambiental, electrónica o sistemas mecánicos.

Se plantea una experiencia participativa en la que las personas pueden seleccionar elementos existentes o crear sus propias morfologías, incorporándolas y combinándolas sobre una plataforma cinética.

Los espacios expositivos y culturales, como museos, galerías y centros culturales, se consideran posibles contextos de implementación, al permitir experiencias abiertas de observación, experimentación y creación colectiva.

## Principio de funcionamiento

El sensor DSM501A registra variaciones de partículas suspendidas en el aire. Estas lecturas son procesadas mediante Arduino Uno y traducidas en señales PWM que regulan la velocidad de un motorreductor conectado a un sistema de engranajes.

En la configuración final, se establece una relación inversa entre el índice experimental de partículas y la velocidad del movimiento:

| Presencia de partículas | Comportamiento |
| --- | --- |
| Baja | Movimiento rápido y vital |
| Media | Movimiento moderado |
| Alta | Movimiento lento y debilitado |

Los valores utilizados corresponden a umbrales experimentales y no representan categorías oficiales de calidad del aire.

## Documentación del proyecto

El repositorio contiene el registro del proceso de diseño, las etapas de prototipado, los componentes electrónicos, las exploraciones morfológicas y los archivos de fabricación digital.

### Índice

- [Bitácora de desarrollo del proyecto](bitacora/Bitacora-proyecto-lowtech.md)
- [Modelos 3D para impresión](modelos-3D/)
- [Registro fotográfico](imagenes/bitacora/)

---

**Morfologías Reactivas — Dispositivos Low-Tech e Interfaces Interactivas**


