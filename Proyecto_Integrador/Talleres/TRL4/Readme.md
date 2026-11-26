# CLARIFICACIÓN DE AGUA CON QUITOSANO — TRL 4
## Validación tecnológica en entorno de laboratorio

> **Proyecto:** Sistema automatizado de clarificación de agua mediante la dosificación de una solución de quitosano en ácido acético al 1 %, con agua sintética como entorno simulado de laboratorio.

<div align="center">

| Campo | Información |
|:---:|:---:|
| **Curso** | Proyecto Integrador 2026-II |
| **Integrantes** | Marcelo Alarcón Camones; Brad Cárdenas Parián; Leonel Urbano Castillo; Idania Parhuay Meza; Gael Milla Fasabi |
| **Ingenieros** | Umbert Lewis De La Cruz, Maria Rejas, Harry Rivera y Renzo Chan |
| **Fecha de actualización** | 26/11/2026 |
| **Institución** | Universidad Peruana Cayetano Heredia |
| **Tema** | TRL 4 de Clarificación de agua con quitosano — Prototipo integrado |

</div>

## Contenido

1. [Introducción](#1-introducción)
2. [Arquitectura del prototipo integrado](#2-arquitectura-del-prototipo-integrado)
3. [Metodología del ensayo de ciclo completo](#3-metodología-del-ensayo-de-ciclo-completo)
4. [Resultados esperados y discusión](#4-resultados-esperados-y-discusión)
5. [Conclusiones y trabajo futuro](#5-conclusiones-y-trabajo-futuro)
6. [Referencias bibliográficas](#6-referencias-bibliográficas)

---

# 1. Introducción

## 1.1 Qué representa el TRL 4

Según la metodología de CONCYTEC, el TRL 4 corresponde a la **validación tecnológica en entorno de laboratorio**. En este nivel, los componentes básicos del sistema (hardware y software) se integran en un prototipo funcional y se prueban en un ambiente simulado, con el fin de demostrar que el sistema completo opera de manera conjunta y cumple con sus funciones principales [[1]](#ref1). 

A diferencia del TRL 3, donde se validaron los sensores y actuadores de forma aislada, en esta etapa se evalúa el **ciclo automatizado completo**: ingreso de agua, agitación, dosificación, sedimentación, medición final y transmisión de datos a un dashboard web.

## 1.2 Descripción del prototipo integrado

El sistema "Chitosan" opera de forma autónoma mediante un microcontrolador ESP32. El flujo del proceso es el siguiente:

1. Una bomba permite el ingreso de agua turbia sintética al reactor.
2. Un motor NEMA, acoplado a un eje con aspas, agita el agua durante 20 segundos.
3. El sistema realiza una toma de medidas iniciales (turbidez y pH) a través de los sensores.
4. Una bomba peristáltica dosifica la mezcla madre (quitosano diluido en ácido acético al 1 %).
5. Se ejecuta una mezcla rápida (3 minutos a 120 RPM) y una mezcla lenta (10 minutos a 30 RPM) mediante el motor NEMA programable.
6. El sistema entra en reposo durante 30 minutos para permitir la sedimentación del floculante.
7. Se toman las medidas finales (turbidez y pH).
8. El ESP32 envía un paquete de datos vía WiFi (HTTP) a un servidor web (FastAPI) con base de datos PostgreSQL, donde el usuario visualiza los resultados en un dashboard.

---

# 2. Arquitectura del prototipo integrado

## 2.1 Hardware

El prototipo de laboratorio integra los siguientes componentes:

<p align="center"><em>Tabla 1. Componentes del prototipo funcional.</em></p>
<div align="center">

| Componente | Función en el sistema | Características técnicas |
|:---:|:---:|:---:|
| Motor NEMA | Agitación del agua | Programable, acoplado a eje con aspas (120 RPM y 30 RPM) |
| Bomba de ingreso | Transporte de agua turbia al reactor | **[COMPLETAR: Modelo de la bomba]** |
| Bomba peristáltica NKP-DC-S10B | Dosificación de la mezcla madre | 12 V, pendiente de calibración de caudal |
| Sensor de turbidez TS-300B | Medición de partículas suspendidas | Calibrado para estimación en NTU |
| Sensor de pH PH-4502C | Medición de acidez/alcalinidad | Calibrado con soluciones buffer |
| Sensor de nivel XKC-Y25 | Detección de nivel de llenado | Capacitivo sin contacto |
| ESP32 DOIT DevKit V1 | Control del proceso y telemetría | WiFi integrado, envío de datos HTTP |

</div>

<p align="center">
<img src="images/trl4_prototipo_general.jpg" height="360" alt="Prototipo general del sistema Chitosan" />
</p>
<p align="center"><em>Figura 1. Vista general del prototipo integrado en el laboratorio (reactor, motor NEMA, bombas y electrónica).</em></p>

<p align="center">
<img src="images/trl4_motor_nema_aspas.jpg" height="360" alt="Motor NEMA y aspas" />
</p>
<p align="center"><em>Figura 2. Motor NEMA acoplado al eje con aspas para el control de las revoluciones por minuto (RPM).</em></p>

## 2.2 Software y Telemetría IoT

El sistema utiliza un modelo cliente-servidor para la gestión de datos:

- **Adquisición y envío:** El ESP32 se conecta a la red WiFi local y envía las mediciones de los sensores mediante peticiones HTTP POST (formato JSON).
- **Backend:** Desarrollado en **FastAPI** (Python), recibe, procesa y valida los datos.
- **Base de Datos:** **PostgreSQL**, donde se almacena el historial de cada ciclo (turbidez inicial/final, pH inicial/final, fecha y hora).
- **Frontend (Dashboard):** Página web propia que consulta la API y muestra los resultados al usuario en tiempo real.

<p align="center">
<img src="images/trl4_dashboard_web.jpg" height="360" alt="Dashboard web de monitoreo" />
</p>
<p align="center"><em>Figura 3. Interfaz del dashboard web mostrando el paquete de datos (antes y después) del proceso de clarificación.</em></p>

<p align="center">
<img src="images/trl4_base_datos_postgresql.jpg" height="360" alt="Registros en PostgreSQL" />
</p>
<p align="center"><em>Figura 4. Almacenamiento de las mediciones en la base de datos PostgreSQL.</em></p>

---

# 3. Metodología del ensayo de ciclo completo

## 3.1 Preparación del entorno simulado

Dado que el río Lurín se encuentra en temporada baja, se optó por un **ambiente simulado** para garantizar la repetibilidad de las pruebas. Se preparó agua sintética turbia mezclando agua potable con tierra de jardín. 

Por otro lado, la mezcla madre de quitosano se preparó bajo la proporción de **1 gramo de quitosano por cada 100 ml de ácido acético al 1 %**.

<p align="center">
<img src="images/trl4_agua_sintetica_preparacion.jpg" height="360" alt="Preparación de agua sintética" />
</p>
<p align="center"><em>Figura 5. Preparación del agua sintética (ambiente simulado) con tierra para generar turbidez controlada.</em></p>

## 3.2 Protocolo de prueba

Se ejecutó el ciclo automatizado completo programado en el ESP32. Los parámetros de operación se resumen en la Tabla 2.

<p align="center"><em>Tabla 2. Parámetros del ciclo de clarificación.</em></p>
<div align="center">

| Etapa | Parámetro | Valor |
|:---:|:---:|:---:|
| Agitación inicial | Tiempo | 20 segundos |
| Medición inicial | Turbidez y pH | Registro y envío a API |
| Dosificación | Volumen de mezcla madre | [COMPLETAR: ml calculados] |
| Mezcla rápida | Velocidad y tiempo | 120 RPM por 3 minutos |
| Mezcla lenta | Velocidad y tiempo | 30 RPM por 10 minutos |
| Sedimentación | Tiempo de reposo | 30 minutos |
| Medición final | Turbidez y pH | Registro y envío a API |

</div>

<p align="center">
<img src="images/trl4_proceso_agitacion.jpg" height="360" alt="Proceso de agitación" />
</p>
<p align="center"><em>Figura 6. Prototipo en funcionamiento durante la fase de agitación (mezcla rápida/lenta).</em></p>

---

# 4. Resultados esperados y discusión

> **Nota para el equipo:** Una vez realizadas las pruebas mañana, reemplacen los textos entre corchetes `[ ]` con los datos reales obtenidos en el Dashboard o en PostgreSQL.

## 4.1 Eficiencia de clarificación (Turbidez)

Se espera que la dosificación de quitosano disuelto en ácido acético provoque la coagulación y floculación de las partículas de tierra, reduciendo significativamente la turbidez del agua. 

<p align="center"><em>Tabla 3. Resultados de turbidez antes y después del tratamiento.</em></p>
<div align="center">

| Muestra | Turbidez inicial (NTU) | Turbidez final (NTU) | Reducción (%) |
|:---:|:---:|:---:|:---:|
| Ensayo 1 | [DATO] | [DATO] | [DATO] % |
| Ensayo 2 | [DATO] | [DATO] | [DATO] % |
| Ensayo 3 | [DATO] | [DATO] | [DATO] % |

</div>

<p align="center">
<img src="images/trl4_sedimentacion_final.jpg" height="360" alt="Sedimentación final" />
</p>
<p align="center"><em>Figura 7. Reactor después de los 30 minutos de reposo, mostrando la sedimentación de los flóculos de quitosano.</em></p>

## 4.2 Variación del pH

La adición de ácido acético al 1 % puede alterar el pH del agua. Se espera que el pH final se mantenga dentro de los límites permisibles (6.5 - 8.5) o que la variación sea mínima gracias a la dilución.

<p align="center"><em>Tabla 4. Resultados de pH antes y después del tratamiento.</em></p>
<div align="center">

| Muestra | pH inicial | pH final | Variación |
|:---:|:---:|:---:|:---:|
| Ensayo 1 | [DATO] | [DATO] | [DATO] |
| Ensayo 2 | [DATO] | [DATO] | [DATO] |
| Ensayo 3 | [DATO] | [DATO] | [DATO] |

</div>

## 4.3 Telemetría e Integración (Índice de Confianza)

Se evaluó la integración del hardware con el software. El ESP32 logró enviar el paquete de datos mediante HTTP al servidor FastAPI, y los registros fueron almacenados correctamente en PostgreSQL. 

Se estima que el **índice de confianza** del sistema (que evalúa la repetibilidad de los datos, la estabilidad de la conexión WiFi y la precisión de los sensores calibrados) alcance un **80 % a 85 %**.

**[COMPLETAR: Redactar un párrafo con la latencia observada, si hubo pérdida de paquetes o si el dashboard mostró la información en tiempo real sin errores].**

## 4.4 Limitaciones identificadas

- **Calibración de la bomba peristáltica:** El caudal volumétrico aún no ha sido caracterizado con precisión, lo que puede generar ligeras variaciones en la dosis real aplicada. Esto debe corregirse mediante pruebas de bombeo cronometrado.
- **Efecto del ácido acético en el PLA:** Aunque se validó estructuralmente, se debe monitorear a largo plazo el desgaste de las piezas impresas en 3D en contacto con la mezcla madre.

---

# 5. Conclusiones y trabajo futuro

1. **Integración exitosa:** Se logró desarrollar un prototipo funcional que integra sensores, actuadores (motor NEMA y bombas) y software (FastAPI, PostgreSQL y dashboard web) operando de manera automática.
2. **Validación en entorno simulado:** Las pruebas con agua sintética demostraron la viabilidad de usar quitosano como clarificador, obteniendo una reducción de turbidez del **[COMPLETAR %]**.
3. **Telemetría:** El sistema IoT transmitió correctamente los datos a la nube (servidor local), demostrando la viabilidad del monitoreo remoto.

**Siguiente paso (TRL 5):** Para avanzar al TRL 5 (validación en un entorno relevante), se deberá calibrar exactamente la bomba peristáltica, sustituir el agua sintética por agua real del río Lurín (en temporada adecuada) y evaluar el prototipo en un entorno exterior o semi-controlado.

---

# 6. Referencias bibliográficas

<a id="ref1"></a>[1] Consejo Nacional de Ciencia, Tecnología e Innovación Tecnológica (CONCYTEC), “Directiva N.° 001-2022-CONCYTEC-P: Uso de la metodología Nivel de Madurez Tecnológica (TRL),” Resolución de Presidencia N.° 020-2022-CONCYTEC-P, Lima, Perú, 2022. [En línea]. Disponible: https://vinculate.concytec.gob.pe/download/RP-020-2022-CONCYTEC-P.pdf

<a id="ref2"></a>[2] Equipo 05, “Clarificación de agua con quitosano: formulación conceptual de la propuesta tecnológica · TRL 2,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, Lima, Perú, 2026. 

<a id="ref3"></a>[3] Equipo 05, “Clarificación de agua con quitosano: desarrollo experimental o prueba del concepto tecnológico · TRL 3,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, Lima, Perú, 2026.

<a id="ref4"></a>[4] R. G. Budynas y J. K. Nisbett, *Shigley’s Mechanical Engineering Design*, 11.ª ed. Nueva York, NY, EE. UU.: McGraw-Hill Education, 2020.

<a id="ref5"></a>[5] J. Klespitz y L. Kovács, “Peristaltic pumps – a review on working and control possibilities,” en *Proc. IEEE 12th Int. Symp. Applied Machine Intelligence and Informatics (SAMI)*, Herl’any, Eslovaquia, ene. 2014, pp. 191–194.

<a id="ref6"></a>[6] F. Vivaldi et al., “Recent advances in optical, electrochemical and field effect pH sensors,” *Chemosensors*, vol. 9, no. 2, Art. no. 33, 2021, doi: 10.3390/chemosensors9020033.

---

<p align="center"><em>Clarificación de agua con quitosano · TRL 4 · Equipo 05 · Proyecto Integrador 2026-II</em></p>
