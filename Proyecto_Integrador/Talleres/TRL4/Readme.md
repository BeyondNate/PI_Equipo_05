# CLARIFICACIÓN DE AGUA CON QUITOSANO — TRL 4
## Validación tecnológica en entorno de laboratorio

> **Proyecto:** Sistema automatizado de clarificación de agua mediante la dosificación de una solución de quitosano en ácido acético al 1 %, con agua sintética como entorno simulado de laboratorio.

<div align="center">

| Campo | Información |
|:---:|:---:|
| **Curso** | Proyecto Integrador 2026-II |
| **Integrantes** | Marcelo Alarcón Camones; Brad Cárdenas Parián; Leonel Urbano Castillo; Idania Parhuay Meza; Gael Milla Fasabi |
| **Ingenieros** | Umbert Lewis De La Cruz, Maria Rejas, Harry Rivera y Renzo Chan |
| **Fecha de actualización** | 01/12/2026 |
| **Institución** | Universidad Peruana Cayetano Heredia |
| **Tema** | TRL 4 de Clarificación de agua con quitosano — Prototipo integrado |

</div>

## Contenido

1. [Introducción](#1-introducción)
2. [Arquitectura del prototipo integrado](#2-arquitectura-del-prototipo-integrado)
3. [Metodología del ensayo de ciclo completo](#3-metodología-del-ensayo-de-ciclo-completo)
4. [Resultados y discusión](#4-resultados-y-discusión)
5. [Conclusiones y trabajo futuro](#5-conclusiones-y-trabajo-futuro)
6. [Referencias bibliográficas](#6-referencias-bibliográficas)

---

# 1. Introducción

## 1.1 Qué representa el TRL 4

Según la metodología de CONCYTEC, el TRL 4 corresponde a la **validación tecnológica en entorno de laboratorio**. En este nivel, los componentes básicos del sistema (hardware y software) se integran en un prototipo funcional y se prueban en un ambiente simulado, con el fin de demostrar que el sistema completo opera de manera conjunta y cumple con sus funciones principales [[1]](#ref1). 

A diferencia del TRL 3, donde se validaron los sensores y actuadores de forma aislada en protoboard, en esta etapa se evalúa el **ciclo automatizado completo**: ingreso de agua, agitación, dosificación, sedimentación, medición final y transmisión de datos a un dashboard web.

## 1.2 Descripción del prototipo integrado

El sistema "Chitosan" opera de forma autónoma mediante un microcontrolador ESP32. El flujo del proceso programado es el siguiente:

1. Una bomba de ingreso (`XY DC12V 385`) permite el llenado del reactor con agua turbia sintética.
2. Un motor NEMA, acoplado a un eje con aspas, agita el agua durante 20 segundos.
3. El sistema realiza una toma de medidas iniciales (turbidez y pH) a través de los sensores.
4. Una bomba peristáltica dosifica la mezcla madre (quitosano diluido en ácido acético al 1 %).
5. Se ejecuta una mezcla rápida (3 minutos a 120 RPM) y una mezcla lenta (10 minutos a 30 RPM) mediante el motor NEMA programable.
6. El sistema entra en reposo durante 30 minutos para permitir la sedimentación del floculante.
7. Se toman las medidas finales (turbidez y pH).
8. El ESP32 envía un paquete de datos vía WiFi (HTTP POST) a un servidor web (FastAPI) con base de datos PostgreSQL.
9. Finalmente, una bomba de desagüe extrae el agua tratada del reactor.

---

# 2. Arquitectura del prototipo integrado

## 2.1 Hardware

El prototipo de laboratorio integra los siguientes componentes:

<p align="center"><em>Tabla 1. Componentes del prototipo funcional.</em></p>
<div align="center">

| Componente | Función en el sistema | Características técnicas |
|:---:|:---:|:---:|
| Motor NEMA | Agitación del agua | Programable, acoplado a eje con aspas (120 RPM y 30 RPM) |
| Bomba de ingreso / desagüe | Transporte de agua al reactor y extracción final | XY DC12V 385 (14150), operación a 12 V |
| Bomba peristáltica NKP-DC-S10B | Dosificación de la mezcla madre | 12 V, pendiente de calibración de caudal exacto |
| Sensor de turbidez TS-300B | Medición de partículas suspendidas | Calibrado para estimación en NTU |
| Sensor de pH PH-4502C | Medición de acidez/alcalinidad | Calibrado con soluciones buffer |
| Sensor de nivel XKC-Y25 | Detección de nivel de llenado | Capacitivo sin contacto |
| Pantalla LED / OLED | Interfaz local del sistema | Muestra el estado actual del proceso (Llenado, Agitación, Reposo, etc.) |
| ESP32 DOIT DevKit V1 | Control del proceso y telemetría | WiFi integrado, envío de datos HTTP |

</div>

<p align="center">
<img src="images/trl4_prototipo_general.jpg" height="360" alt="Prototipo general del sistema Chitosan" />
</p>
<p align="center"><em>Figura 1. Vista general del prototipo integrado en el laboratorio (reactor, motor NEMA, bombas, cableado y electrónica).</em></p>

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

---

# 3. Metodología del ensayo de ciclo completo

## 3.1 Preparación del entorno simulado y proceso de agitación

Dado que el río Lurín se encuentra en temporada baja, se optó por un **ambiente simulado** para garantizar la repetibilidad de las pruebas. Se preparó agua sintética turbia mezclando agua potable con tierra de jardín, buscando alcanzar una turbidez de referencia de 150 NTU. 

Por otro lado, la mezcla madre de quitosano se preparará bajo la proporción de **1 gramo de quitosano por cada 100 ml de ácido acético al 1 %**.

Una vez preparada el agua sintética, esta ingresa al reactor. Para garantizar la homogeneización de la muestra y simular las condiciones de mezcla del tratamiento, el sistema utiliza un motor NEMA acoplado a un eje con aspas. En la siguiente animación se puede observar el funcionamiento del agitador en el agua turbia durante las fases programadas:

<p align="center">
  <img width="848" height="480" alt="Agitacion_chitosan" src="https://github.com/user-attachments/assets/6297049c-2fea-4331-830b-ee899be61a06" />
</p>
<p align="center"><em>Figura 4. Animación del funcionamiento del motor NEMA y las aspas durante la fase de agitación programada (120 RPM y 30 RPM) sobre el agua sintética.</em></p>

## 3.2 Protocolo de prueba

Se ejecutó el ciclo automatizado completo programado en el ESP32. El sistema pasa por las etapas de llenado, agitación inicial, dosificación, mezcla rápida, mezcla lenta, sedimentación y desagüe. Los parámetros de operación se resumen en la Tabla 2.

<p align="center"><em>Tabla 2. Parámetros del ciclo de clarificación.</em></p>
<div align="center">

| Etapa | Parámetro | Valor |
|:---:|:---:|:---:|
| Agitación inicial | Tiempo | 20 segundos |
| Medición inicial | Turbidez y pH | Registro y envío a API |
| Dosificación | Volumen de mezcla madre | Pendiente de calibración |
| Mezcla rápida | Velocidad y tiempo | 120 RPM por 3 minutos |
| Mezcla lenta | Velocidad y tiempo | 30 RPM por 10 minutos |
| Sedimentación | Tiempo de reposo | 30 minutos |
| Medición final | Turbidez y pH | Registro y envío a API |

</div>

> **Nota sobre las evidencias visuales:** El ciclo de llenado, agitación y desagüe del agua (incluyendo el cableado y la pantalla de control) puede visualizarse en el **Video 1** adjunto en la sección 4.1.

---

# 4. Resultados y discusión

## 4.1 Validación de la integración electromecánica y de software

Se logró la integración exitosa de todos los subsistemas del prototipo. A través de las pruebas de funcionamiento documentadas en el video adjunto, se validó que:
1. La bomba `XY DC12V 385` transporta el agua sintética al reactor.
2. El motor NEMA ejecuta de manera autónoma las rutinas de agitación programadas.
3. La bomba de desagüe extrae el agua del reactor al finalizar el ciclo.
4. La pantalla LED/OLED muestra en tiempo real la etapa del proceso en la que se encuentra el sistema.
5. El ESP32 envía correctamente los paquetes de datos vía HTTP al servidor FastAPI, y estos se visualizan en el Dashboard web.

### 🎥 Demostración del Prototipo en Funcionamiento

A continuación, se presenta el video de validación del sistema. En él se observa el cableado general, el funcionamiento de las aspas, la pantalla LED de control y el ciclo de bombeo, agitación y desagüe:

<p align="center">
  <video src="https://github.com/user-attachments/assets/f3231706-c38a-457d-a377-302ddf049172" controls="controls" width="600" style="max-width: 100%;">
    Tu navegador no soporta la etiqueta de video. Puedes verlo <a href="https://github.com/user-attachments/assets/f3231706-c38a-457d-a377-302ddf049172">haciendo clic aquí</a>.
  </video>
</p>
<p align="center"><em>Video 1. Demostración del sistema automatizado: cableado, aspas, pantalla de control y ciclo de agua.</em></p>

## 4.2 Estado de las pruebas químicas y dosificación

Es importante destacar que, en esta fase de validación tecnológica (TRL 4), el enfoque principal ha sido la **operatividad del sistema automatizado**. Las pruebas de clarificación con quitosano (que implican medir la reducción de turbidez y la variación del pH) se encuentran en fase de preparación. 

El sistema está completamente armado y listo para ejecutar el protocolo químico. Sin embargo, la dosificación exacta y los tiempos de agitación óptimos **aún deben ser validados experimentalmente** para encontrar el punto de equilibrio donde el quitosano actúe con mayor eficiencia sin alterar drásticamente el pH.

<p align="center">
<img src="images/trl4_sedimentacion_final.jpg" height="360" alt="Sedimentación final" />
</p>
<p align="center"><em>Figura 5. Reactor después del reposo mostrando la separación del agua (prueba pendiente con quitosano).</em></p>

## 4.3 Limitaciones identificadas

- **Calibración de la bomba peristáltica:** El caudal volumétrico debe ser caracterizado con precisión para garantizar que la dosis de quitosano sea exacta.
- **Optimización de tiempos:** Los tiempos de agitación y sedimentación actuales son parámetros de diseño iniciales, sujetos a modificación tras las pruebas con el polímero.
- **Efecto del ácido acético:** Aunque se estima que la dilución al 1% mantendrá el pH dentro de los límites, esto debe comprobarse en la siguiente fase con el sensor de pH calibrado.

---

# 5. Conclusiones y trabajo futuro

1. **Prototipo funcional validado:** Se desarrolló con éxito un sistema automatizado para la clarificación de agua, integrando hardware (motor NEMA, bombas, sensores, pantalla de control) y software (FastAPI, PostgreSQL, dashboard IoT) que opera de forma autónoma.
2. **Telemetría operativa:** La comunicación entre el ESP32 y la base de datos funciona correctamente, permitiendo el monitoreo remoto del proceso.
3. **Preparación para la fase química:** El sistema mecánico y de software se encuentra en condiciones óptimas para iniciar los ensayos de dosificación con quitosano. 

**Siguiente paso (Transición al TRL 5):** 
- Calibrar la bomba peristáltica para dosificar volúmenes exactos.
- Ejecutar el protocolo con quitosano en agua sintética para evaluar la eficiencia de remoción y el impacto real en el pH.
- Realizar ajustes en los tiempos de agitación según los resultados obtenidos con el polímero.

---

# 6. Referencias bibliográficas

<a id="ref1"></a>[1] Consejo Nacional de Ciencia, Tecnología e Innovación Tecnológica (CONCYTEC), “Directiva N.° 001-2022-CONCYTEC-P: Uso de la metodología Nivel de Madurez Tecnológica (TRL),” Resolución de Presidencia N.° 020-2022-CONCYTEC-P, Lima, Perú, 2022. [En línea]. Disponible: https://vinculate.concytec.gob.pe/download/RP-020-2022-CONCYTEC-P.pdf

<a id="ref2"></a>[2] Equipo 05, “Clarificación de agua con quitosano: formulación conceptual de la propuesta tecnológica · TRL 2,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, Lima, Perú, 2026. 

<a id="ref3"></a>[3] Equipo 05, “Clarificación de agua con quitosano: desarrollo experimental o prueba del concepto tecnológico · TRL 3,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, Lima, Perú, 2026.

<a id="ref4"></a>[4] R. G. Budynas y J. K. Nisbett, *Shigley’s Mechanical Engineering Design*, 11.ª ed. Nueva York, NY, EE. UU.: McGraw-Hill Education, 2020.

<a id="ref5"></a>[5] J. Klespitz y L. Kovács, “Peristaltic pumps – a review on working and control possibilities,” en *Proc. IEEE 12th Int. Symp. Applied Machine Intelligence and Informatics (SAMI)*, Herl’any, Eslovaquia, ene. 2014, pp. 191–194.

---

<p align="center"><em>Clarificación de agua con quitosano · TRL 4 · Equipo 05 · Proyecto Integrador 2026-II</em></p>
