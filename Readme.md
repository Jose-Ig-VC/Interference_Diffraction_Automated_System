
# Sistema Automatizado de Medición de Patrones de Interferencia y Difracción

**Desarrollo realizado en el Laboratorio de Óptica Fotónica de la Facultad de Ciencias de la Universidad Nacional de Ingeniería (UNI), Perú.**

Este proyecto consiste en el diseño, construcción e implementación de un instrumento automatizado para el registro de patrones de interferencia y difracción de la luz. El sistema integra electrónica de adquisición basada en Arduino, un mecanismo de desplazamiento lineal accionado por un motor paso a paso, un detector fotosensible (LDR) y una interfaz gráfica desarrollada en Python.

Los datos adquiridos permiten representar la respuesta eléctrica del detector en función de su posición y analizar las características espaciales de los patrones ópticos. Asimismo, se emplea el software **CASSY Lab 2** como herramienta complementaria para la representación y comparación de los resultados experimentales con los modelos teóricos correspondientes.

---

## English Version

### Automated System for Measuring Interference and Diffraction Patterns

This project was developed at the Photonics Optics Laboratory, Faculty of Sciences, National University of Engineering (UNI), Peru.

The project focuses on the design, construction, and implementation of an automated instrument for recording optical interference and diffraction patterns. The system integrates Arduino-based data acquisition electronics, a stepper motor-driven linear displacement mechanism, a light-dependent resistor (LDR) sensor, and a graphical user interface developed in Python.

The acquired data are used to represent the detector's electrical response as a function of its position and to analyze the spatial characteristics of optical patterns. Additionally, **CASSY Lab 2** is employed as a complementary tool for data visualization and comparison between experimental results and theoretical models.

---

## Version Française

### Système automatisé de mesure des figures d’interférence et de diffraction

Ce projet a été développé au Laboratoire d’Optique Photonique de la Faculté des Sciences de l’Université Nationale d’Ingénierie (UNI), au Pérou.

Il porte sur la conception, la construction et la mise en œuvre d’un instrument automatisé permettant d’enregistrer des figures d’interférence et de diffraction optiques. Le système intègre une électronique d’acquisition de données basée sur Arduino, un mécanisme de déplacement linéaire entraîné par un moteur pas à pas, un capteur photosensible (LDR) et une interface graphique développée en Python.

Les données acquises permettent de représenter la réponse électrique du détecteur en fonction de sa position et d’analyser les caractéristiques spatiales des figures optiques. En complément, le logiciel **CASSY Lab 2** est utilisé pour visualiser les données et comparer les résultats expérimentaux aux modèles théoriques correspondants.

---

## Problemática

En las actividades experimentales del curso de **Óptica Clásica**, especialmente en los laboratorios dedicados a los fenómenos de interferencia y difracción, la caracterización de los patrones ópticos suele realizarse mediante observación visual y mediciones manuales.

Este procedimiento presenta limitaciones asociadas a la intervención del observador, la resolución espacial de las mediciones y la dificultad para registrar sistemáticamente la distribución de la señal a lo largo del patrón óptico.

Frente a estas limitaciones, surge la necesidad de desarrollar un sistema automatizado que permita desplazar un detector fotosensible, adquirir datos de manera sistemática y visualizar la respuesta eléctrica en función de la posición. De esta manera, se busca facilitar el análisis experimental de los patrones ópticos, reducir la intervención manual y disponer de registros digitales para su posterior procesamiento y comparación con los modelos teóricos.

---

## Integrantes :rocket:

| Photo | Name | Role |
|:---:|:---:|:---|
| <img src="Resources/Jose-Vilchez.jpeg" width="350"> | **Jose Ignacio Vilchez Cayetano** | Responsable del desarrollo e integración del proyecto: electrónica, programación, óptica y diseño mecánico. |

---

## Alcances y evolución del proyecto

El proyecto se desarrolló progresivamente durante el año 2026, mediante dos etapas principales de desarrollo, identificadas como las series **1.x** y **2.x**.

Cada etapa incorporó mejoras en la arquitectura electrónica, el sistema electromecánico y el entorno de programación, permitiendo evolucionar desde un prototipo inicial hasta una versión más integrada del instrumento.

- **Serie 1.x:** desarrollo del prototipo inicial, integración del mecanismo de desplazamiento, adquisición electrónica mediante Arduino y primera interfaz gráfica desarrollada con Tkinter.
- **Serie 2.x:** optimización del sistema, rediseño e integración electrónica, mejoras en el firmware y migración de la interfaz gráfica a PyQt5.

El alcance experimental presentado se centra en el registro de patrones de difracción de Fraunhofer producidos por rendijas simples de diferentes anchos, utilizando un láser He–Ne y un detector LDR.

El instrumento registra directamente la señal eléctrica del circuito fotosensible en función de la posición. Por tanto, los datos no representan una medición absoluta de intensidad óptica, ya que no se ha realizado una caracterizacion del detector.

---

**Desarrollo e integración:** Laboratorio de Óptica Fotónica — Facultad de Ciencias, UNI.  
**Año:** 2026
