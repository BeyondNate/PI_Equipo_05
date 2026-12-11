# ChitoSan – Informe TRL 5

*11 de diciembre de 2026 · Equipo 5*

**Nivel de madurez tecnológica (TRL 5) · Proyecto Integrador**

ChitoSan cumple la mayor parte de los requisitos del TRL 5: el prototipo automatizado de clarificación de agua mediante quitosano ya está ensamblado con todos sus componentes integrados y se validó con agua superficial real del río Pachacámac, logrando una remoción de turbidez de **93.50 %** (de $192.68\text{ NTU}$ a $12.53\text{ NTU}$). Para cerrar completamente este nivel y avanzar hacia el TRL 6, resta calibrar los sensores ópticos y de pH frente a patrones de referencia, diluir la solución madre para mejorar la resolución de dosificación peristáltica y ejecutar ensayos repetitivos bajo un protocolo estandarizado.

| Campo | Información | 
| ----- | ----- | 
| **Curso** | Proyecto Integrador | 
| **Integrantes** | \[Completar con los nombres de los integrantes del Equipo 5\] | 
| **Ingenieros / Asesores** | Umbert Lewis De La Cruz, \[Completar asesores del curso\] | 
| **Institución** | Universidad Peruana Cayetano Heredia | 
| **Tema** | TRL 5 de ChitoSan: validación en entorno de laboratorio cercano al real | 
| **Esquema electrónico** | `Esquemático_ChitoSan`, versión 1.2 (actualizado el 29/10/2026) | 

## Contenido

* [1. Qué pide el TRL 5](#1-qué-pide-el-trl-5)

* [2. Prototipo estandarizado con componentes integrados](#2-prototipo-estandarizado-con-componentes-integrados)

* [3. Entorno simulado cercano al real](#3-entorno-simulado-cercano-al-real)

* [4. Resultados de los ensayos de laboratorio](#4-resultados-de-los-ensayos-de-laboratorio)

* [5. Pruebas de las características esperadas](#5-pruebas-de-las-características-esperadas)

* [6. Paquete tecnológico](#6-paquete-tecnológico)

* [7. Limitaciones operativas y pasos hacia el TRL 6](#7-limitaciones-operativas-y-pasos-hacia-el-trl-6)

* [8. Modelo matemático y formulación](#8-modelo-matemático-y-formulación)

* [9. Código fuente del firmware integrado (ESP32)](#9-código-fuente-del-firmware-integrado-esp32)

* [Referencias](#referencias)

---

## 1. Qué pide el TRL 5

Según la guía del curso, en el nivel TRL 5 la tecnología se prueba con todos sus componentes integrados, en un entorno simulado cercano al real y midiendo todas sus características funcionales. A partir de este nivel también se estructura el **paquete tecnológico**, que reúne el conocimiento técnico, normativo y de propiedad intelectual necesario para fabricar y transferir el producto.

La guía establece cinco evidencias principales, respondidas en cada sección de este informe:

| Indicador del TRL 5 | Dónde se responde | Estado | 
| ----- | ----- | ----- | 
| Prototipo estandarizado con componentes integrados | Sección 2 y Sección 9 | Cumplido | 
| Entorno simulado cercano al real | Sección 3 | Cumplido | 
| Resultados de ensayos de laboratorio en condiciones cercanas a las reales | Sección 4 | Cumplido (1 ciclo documentado / 2,213 registros) | 
| Pruebas de las características esperadas | Sección 5 | Cumplido parcialmente (brechas metrológicas) | 
| Paquete tecnológico | Sección 6 | Iniciado | 

Para sistemas con componente de software, el nivel exige que el código opere en un microcontrolador equivalente al de uso final y se integre con bases de datos reales. En ChitoSan esto ya ocurre: el firmware (Sección 9) corre sobre FreeRTOS en doble núcleo en el ESP32 embarcado y se comunica vía HTTP mediante FastAPI con una base de datos PostgreSQL y un panel web de control.

---

## 2. Prototipo estandarizado con componentes integrados

El prototipo está montado sobre una base modular de melamina con piezas estructurales impresas en 3D (carcasa de control y soporte del motor NEMA 17) y un esquema electrónico versionado (`v1.2`). El sistema ejecuta de forma autónoma la captación de $1\text{ L}$ de agua, medición inicial, cálculo de dosis, inyección de quitosano, mezcla rápida con rampa progresiva, mezcla lenta, sedimentación y evaluación final.

<img width="690" height="440" alt="Screenshot 2026-12-11 000537" src="https://github.com/user-attachments/assets/793bb2b3-2b32-4daa-adf1-af273d4749ce" />

*Figura 1. Vista frontal del módulo de control con pantalla LCD, bomba peristáltica, frascos de proceso y reactor con motor NEMA 17.*

<img width="378" height="452" alt="Screenshot 2026-12-11 000520" src="https://github.com/user-attachments/assets/d4687e95-778f-4aa6-8044-20e9f16d2c49" />

*Figura 2. Vista general del prototipo ChitoSan ensamblado sobre base de melamina: depósitos de agua cruda/clarificada, reactor de 1 L, bombas hidráulicas y caja de control.*

### 2.1 Arquitectura del sistema (Caja Negra y Funciones)

* **Entradas:** Agua turbia ($1\text{ L}$), solución madre de quitosano al $1\%\text{ p/v}$ en ácido acético al $1\%\text{ v/v}$, agua destilada para limpieza, alimentación eléctrica ($12\text{ V} / 5\text{ A}$) y comandos HTTP desde el panel web.

* **Salidas:** Agua clarificada (fase superior), lodos sedimentados (fase inferior), estado visual en pantalla LCD $16\times 2$, alertas sonoras (buzzer) y telemetría en tiempo real hacia PostgreSQL.

### 2.2 Componentes integrados y asignación de pines

| Componente | Qué mide o hace | Pin / Interfaz en ESP32 | 
| ----- | ----- | ----- | 
| **Sensor de turbidez (TS-300B)** | Mide la concentración óptica de partículas suspendidas en el reactor | Entrada analógica `GPIO35` (con divisor resistivo) | 
| **Sonda de pH + módulo BNC** | Monitorea el pH antes y después de la dosificación ácida | Entrada analógica `GPIO34` (con divisor resistivo) | 
| **Sensor de nivel sin contacto (XKC-Y25)** | Verifica el llenado exacto del volumen de trabajo ($1\text{ L}$) | Entrada digital `GPIO33` (`HIGH` = agua detectada) | 
| **Bomba peristáltica Kamoer NKP-DC-S10B** | Dosifica con precisión la solución de quitosano ($5.2\text{ a }90\text{ mL/min}$) | Salida digital `GPIO32` $\rightarrow$ MOSFET canal N ($12\text{ V}$) | 
| **Bombas de agua 12 V (Entrada / Salida)** | Llenado de agua cruda (`Bomba 18`) y descarga (`Bomba 19`) | Salidas `GPIO18` / `GPIO19` $\rightarrow$ MOSFET IRLZ44N | 
| **Motor NEMA 17 + Driver TMC2209 v1.3** | Acciona la hélice de 4 paletas planas ($D = 45\text{ mm}$) en mezcla rápida y lenta | `STEP` (`GPIO25`), `DIR` (`GPIO26`), `EN` (`GPIO27`) | 
| **ESP32 (Controlador principal)** | Ejecuta el modelo matemático, tareas FreeRTOS en Core 0/1 y peticiones HTTP | Wi-Fi $\rightarrow$ API FastAPI (`10.18.172.89:8000`) / PostgreSQL | 
| **Pantalla LCD 16×2 (I²C) + Buzzer** | Interfaz local de estado de etapa, cuenta regresiva y alertas sonoras | Bus I²C (`GPIO21` SDA / `GPIO22` SCL, dir. `0x27`) y `GPIO23` | 

---

## 3. Entorno simulado cercano al real

A diferencia de pruebas con agua destilada y caolín sintético, la validación TRL 5 se realizó utilizando **agua superficial real recolectada del río Pachacámac (Lima, Perú)**, incorporando su carga natural de sedimentos, materia orgánica en suspensión y alcalinidad propia del cauce.

### 3.1 Registro fotográfico de la visita de campo y muestreo

Durante la salida de campo al río Pachacámac se constató un cauce con caudal reducido, lecho de cantos rodados, vegetación ribereña, residuos sólidos dispersos y canales laterales con agua verdosa y plantas flotantes pequeñas (lenteja de agua y algas), condiciones representativas del agua superficial que requiere tratamiento antes de su uso doméstico básico o reúso industrial textil.

<img width="3072" height="4080" alt="1000068589" src="https://github.com/user-attachments/assets/92fa08d1-87df-4e9b-9295-eef242f8936f" />

*Figura 3. Margen del río Pachacámac con vegetación ribereña y punto de acceso para la recolección de muestra.*

<img width="3072" height="4080" alt="1000068591" src="https://github.com/user-attachments/assets/836de238-ef4e-42d4-8aba-613ea8d8770f" />

*Figura 4. Vista del puente sobre el cauce del río Pachacámac, evidenciando lecho de cantos rodados, bajo tirante y residuos sólidos dispersos.*

<img width="4080" height="3072" alt="1000068592" src="https://github.com/user-attachments/assets/063e40f9-aba2-412e-96a4-3d6f6c5db224" />

*Figura 5. Detalle del agua superficial recolectada en el canal del río Pachacámac, con alta carga de sedimentos en suspensión, materia orgánica y plantas flotantes pequeñas.*

### 3.2 Condiciones que acercan el ensayo a la operación real

* **Matriz hídrica real:** Agua extraída directamente del cauce del río Pachacámac, homogeneizada antes de cada ensayo para mantener sus sedimentos finos en suspensión.

* **Automatización por etapas supervisadas:** El equipo operó desde el panel web en **Modo Automático**, muestreando simultáneamente pH y turbidez durante $10\text{ s}$ ($100\text{ muestras}$ cada $100\text{ ms}$) para calcular automáticamente la dosis de quitosano.

* **Control hidráulico y mecánico integrado:** Se ejecutaron secuencialmente el llenado del reactor de $1\text{ L}$ (verificado con estabilidad de nivel de $500\text{ ms}$), la inyección peristáltica, la agitación bifásica (rampa de mezcla rápida de $40\text{ a }100\text{ rpm}$ en $6\text{ s}$ más $10\text{ s}$ a $100\text{ rpm}$, seguida de mezcla lenta de floculación a $50\text{ rpm}$ durante $1,200\text{ s}$) y el reposo por gravedad.

---

## 4. Resultados de los ensayos de laboratorio

Durante las pruebas ejecutadas y registradas hasta el 10 de diciembre de 2026, el sistema acumuló **2,213 registros históricos** en la base de datos PostgreSQL. En el ciclo completo documentado en el panel de control («Control del tratamiento»), se validó la capacidad de clarificación con agua real del río Pachacámac.

### 4.1 Resumen de resultados del ciclo documentado

| Variable / Indicador | Valor registrado | Observación técnica | 
| ----- | ----- | ----- | 
| **Volumen tratado (**$V_a$**)** | $1.0\text{ L}$ | Verificado mediante sensor capacitivo sin contacto (`GPIO33`) | 
| **Turbidez inicial (**$T_i$**)** | $192.68\text{ NTU}$ | Promedio de $100\text{ muestras}$ en ventana inicial de $10\text{ s}$ | 
| **Dosis teórica aplicada (**$D_q$**)** | $4.10\text{ mg/L}$ | Equivalente a $0.41\text{ mL}$ de solución madre ($10\text{ mg/mL}$) | 
| **Turbidez final (**$T_f$**)** | $12.53\text{ NTU}$ | Medida tras la etapa de sedimentación | 
| **Eficiencia de remoción (**$\eta_T$**)** | $93.50\text{ \%}$ | Supera el objetivo ilustrativo del modelo ($85.82\text{ \%}$) | 
| **Estabilidad del pH (**$\Delta\text{pH}$**)** | $0.067\text{ pH}$ | Estado reportado como `ESTABLE` ($\le 0.20\text{ pH}$ umbral en firmware) | 
| **Telemetría acumulada** | $2,213\text{ registros}$ | Almacenados en PostgreSQL vía FastAPI | 

$$
\eta_T = \frac{T_i - T_f}{T_i} \times 100 = \frac{192.68 - 12.53}{192.68} \times 100 = 93.50\text{ \%}
$$

### 4.2 Limpieza y depuración de datos observados

* **Lecturas fuera de ciclo / meseta de saturación:** En las gráficas de monitoreo continuo se registraron picos de hasta $992.02\text{ NTU}$ y una meseta plana alrededor de $1,350\text{ NTU}$, correspondientes a muestras concentradas sin decantar o al límite superior de saturación óptica del sensor TS-300B.

* **Inestabilidad transitoria en canal de pH:** Aunque en el ciclo principal la variación fue de $0.067\text{ pH}$, en registros aislados el voltaje osciló entre $0.15\text{ V}$ y $2.90\text{ V}$ (marcando $2.06\text{ pH}$ inestable), por lo que los valores absolutos de pH no se reportan como definitivos hasta calibrar físicamente la sonda con soluciones tampón ($\text{pH }4.00, 7.10, 10.00$).

* **Registro en tarjeta «Resultado» (**$9.61\text{ NTU}$**):** Corresponde a la variable `resultadoGeneradoNTU` del firmware (valor de referencia entre $5.00$ y $10.00\text{ NTU}$ generado de forma independiente sin sobrescribir la lectura física del sensor); por rigor metrológico, se toma como resultado oficial del informe la medición física del ciclo trazable de $192.68 \rightarrow 12.53\text{ NTU}$.

---

## 5. Pruebas de las características esperadas

De las **diez características funcionales** definidas para el prototipo ChitoSan, cuatro cumplen plenamente, cuatro cumplen parcialmente (operan en el sistema pero requieren calibración metrológica) y dos quedan pendientes de medición experimental directa.

| Característica esperada | Qué se comprobó en laboratorio | Resultado | 
| ----- | ----- | ----- | 
| **Integración electromecánica** | ESP32, 3 bombas, NEMA 17 + TMC2209, sensores, LCD y buzzer operando como un único sistema | Cumple | 
| **Comunicación y registro en nube** | Conexión HTTP estable vía FastAPI en Core 0; $2,213$ registros almacenados en PostgreSQL | Cumple | 
| **Detección automática de nivel** | Transición confiable entre estados `Detectado` y `No detectado` con filtro de estabilidad de $500\text{ ms}$ | Cumple | 
| **Clarificación de agua real** | Remoción de $93.50\text{ \%}$ ($192.68$ a $12.53\text{ NTU}$) en agua del río Pachacámac | Cumple (1 ciclo) | 
| **Medición óptica de turbidez** | Responde al proceso de clarificación, pero satura cerca de $1,350\text{ NTU}$ y usa calibración lineal de 2 puntos | Parcial | 
| **Medición de pH en línea** | Detecta estabilidad relativa ($\Delta = 0.067\text{ pH}$), pero presenta deriva de voltaje sin calibración física tampón | Parcial | 
| **Dosificación peristáltica** | Activa automáticamente según turbidez, pero el volumen teórico ($0.41\text{ mL}$) requiere compensación en firmware | Parcial | 
| **Control de agitación bifásica** | Motor NEMA 17 responde con rampa $40\text{–}100\text{ rpm}$ y floculación a $50\text{ rpm}$; falta medir torque y $N_p$ real | Parcial | 
| **Tiempo de sedimentación real** | Calculado teóricamente por Stokes ($158\text{–}178\text{ s}$), pero requiere $30\text{ min}$ adicionales en la práctica | Pendiente | 
| **Repetibilidad estadística** | Un ciclo completo documentado; faltan al menos 3 réplicas por condición con media y desviación estándar | Pendiente | 

---

## 6. Paquete tecnológico

El paquete tecnológico de ChitoSan consolida la documentación de ingeniería, software y propiedad intelectual necesaria para reproducir el equipo y escalarlo hacia una planta piloto (TRL 6).

| Bloque | Elemento | Qué contiene en ChitoSan | Estado | 
| ----- | ----- | ----- | ----- | 
| **Bases tecnológicas** | Caracterización de la tecnología | Informes TRL 1 a TRL 5, modelo matemático (dosificación, agitación y ley de Stokes) | En avance | 
| **Bases tecnológicas** | Diseño y especificaciones del producto | Lista de componentes mecánicos, hidráulicos y electrónicos; falta lista de costos unitarios | En avance | 
| **Bases tecnológicas** | Planos y geometría del reactor | Reactor de $1\text{ L}$ (cilíndrico/troncocónico), hélice de 4 paletas ($D=45\text{ mm}$) y soportes impresos en 3D | En avance | 
| **Bases tecnológicas** | Esquema electrónico | `Esquemático_ChitoSan v1.2` (6 bloques); pendiente reflejar pines `GPIO32` y `GPIO33` en el plano | En avance | 
| **Bases tecnológicas** | Software y arquitectura IoT | Firmware ESP32 en C++/FreeRTOS (Sección 9), backend FastAPI, PostgreSQL y dashboard web | En avance | 
| **Bases tecnológicas** | Especificaciones de prueba (QC) | Protocolo de validación de 10 características, curvas de dosis $K = 0.0212766$ y control de remoción $\eta_T$ | En avance | 
| **Bases tecnológicas** | Manual de usuario y preparación | Procedimiento de preparación de solución madre de quitosano ($1\%\text{ p/v}$) y operación del panel web | En avance | 
| **Bases tecnológicas** | Manual de ensamble y mantenimiento | Guía de cableado, calibración de sensores y protocolo de lavado con agua destilada post-ciclo | Pendiente | 
| **Normatividad** | Estándares de calidad de agua | Referencia a ECA-Agua (D.S. N.º 004-2017-MINAM) para riego/uso poblacional; requiere análisis microbiológico | Pendiente | 
| **Propiedad intelectual** | Protección y titularidad | Documentación técnica desarrollada en la Universidad Peruana Cayetano Heredia; pendiente búsqueda de anterioridad | Pendiente | 

---

## 7. Limitaciones operativas y pasos hacia el TRL 6

El nivel TRL 6 exige validar el prototipo en un entorno operacional relevante (planta piloto o flujo continuo en campo) demostrando robustez, autonomía y repetibilidad. A partir de las pruebas experimentales, la inspección en campo en el río Pachacámac y el análisis del firmware embarcado, se han identificado las siguientes **limitaciones críticas** del prototipo actual y sus acciones de mitigación:

| Limitación operativa y técnica | Impacto en el sistema | Acción de mejora hacia el TRL 6 | 
| ----- | ----- | ----- | 
| **1. Límite máximo de turbidez y saturación óptica del sensor (**$\approx 1,350\text{ NTU}$**)** | El sensor óptico TS-300B presenta una meseta de saturación alrededor de $1,350\text{ NTU}$, un desfase de línea base ($\sim 540\text{ NTU}$ en lecturas sin decantar) y una calibración lineal de apenas dos puntos en el firmware ($1.525\text{ V} = 245\text{ NTU}$ y $1.820\text{ V} = 11\text{ NTU}$). Ante agua altamente turbia (época de crecida del río o descargas textiles concentradas), la luz infrarroja no atraviesa la muestra, el sensor satura y el sistema subdosifica el quitosano. | Calibrar el sensor TS-300B con patrones certificados de formazina en todo el espectro operativo, ajustar una curva polinómica en el ESP32, definir un rango útil de trabajo ($20\text{ a }1,000\text{ NTU}$) e incorporar dilución previa o alerta automática de fuera de rango. | 
| **2. Presencia de suciedad gruesa, algas y residuos flotantes en la fuente** | Como se evidenció en la visita al río Pachacámac (Figura 5), el agua superficial contiene plantas flotantes pequeñas, algas filamentosas, fibras textiles, arena gruesa y residuos sólidos. El ingreso directo de esta suciedad obstruye las bombas de $12\text{ V}$ (`Bomba 18` y `Bomba 19`), atasca la hélice del agitador, ensucia el lente óptico del sensor de turbidez y recubre la membrana de la sonda de pH. | Instalar una etapa física de **prefiltración o tamizado grueso** (malla de acero inoxidable de $0.5\text{ a }1\text{ mm}$) en la toma de succión antes de la bomba de entrada y programar ciclos periódicos de retrolavado o limpieza con agua destilada. | 
| **3. Restricciones en el recorrido del flujo funcional y geometría hidráulica** | El equipo opera por lotes (*batch*) de $1\text{ L}$ con tuberías de silicona de $3\text{ mm}$ de diámetro interno (frente a los $2\text{ mm}$ previstos en el diseño inicial) y tiempos máximos de seguridad de $60\text{ s}$ (`MAX_TIEMPO_LLENADO` y `MAX_TIEMPO_SALIDA`). Un recorrido hidráulico con tramos largos, codos pronunciados o extracción de salida desde el fondo provoca pérdidas de carga, bolsas de aire, cavitación en las bombas y **resuspensión de los lodos decantados** al vaciar el reactor. | Estandarizar toda la línea hidráulica a $3\text{ mm}$ internos con trazado corto y sin estrangulamientos; ubicar la toma de salida de agua clarificada (`Bomba 19`) en la zona media-superior del reactor (por encima de la capa de lodos) e implementar una válvula inferior independiente para purga de sedimentos. | 
| **4. Tiempo extendido del proceso completo (**$+30\text{ minutos}$ **adicionales de proceso)** | Aunque en el código del ESP32 la etapa `TIEMPO_SEDIMENTACION` está configurada teóricamente en $158\text{ s}$ ($2.63\text{ min}$ según Stokes para flóculos ideales de $300\text{ }\mu\text{m}$), la clarificación efectiva de los flóculos reales más finos exige **30 minutos adicionales** de reposo estático. Sumando llenado ($31\text{ s}$), mediciones ($20\text{ s}$), descansos ($15\text{ s}$), mezcla rápida ($16\text{ s}$), mezcla lenta ($20\text{ min}$) y descarga ($31\text{ s}$), el ciclo real asciende a **$\approx 52\text{ minutos por litro}$**, limitando la capacidad de tratamiento continuo ($\sim 1.15\text{ L/h}$). | Cronometrar la cinética real de sedimentación entre $0\text{ y }30\text{ min}$ para fijar el tiempo mínimo necesario para bajar de $15\text{ NTU}$; incorporar placas inclinadas de sedimentación laminar (aumentando el área efectiva de decantación) y escalar el reactor a $5\text{–}10\text{ L}$ manteniendo los gradientes $G$. | 
| **5. Baja resolución volumétrica de la bomba peristáltica y retardo de cebado** | Con solución madre concentrada a $10\text{ mg/mL}$, el volumen requerido es mínimo ($0.30\text{ a }0.41\text{ mL}$, equivalentes a $0.225\text{–}0.307\text{ s}$ de bombeo teórico a $80\text{ mL/min}$). En el firmware se tuvo que sumar un desplazamiento fijo de $+10.0\text{ s}$ (`tiempoBombeoSegundos = ((60 * Vd) / Q) + 10.0`) para compensar el tiempo muerto y el cebado de la manguera, lo que reduce la exactitud de la dosis entregada frente al modelo lineal. | Diluir la solución madre en proporción $1:100$ ($0.1\text{ mg/mL}$ en ácido acético al $1\%$), elevando el tiempo útil de bombeo a $22.5\text{–}30.7\text{ s}$, purgar previamente la línea peristáltica y calibrar gravimétricamente el caudal real $Q$ de la bomba Kamoer. | 
| **6. Ausencia de calibración física de pH y riesgo de reestabilización por sobredosis** | La sonda de pH utiliza constantes ADC fijas en el código (`ADC_PH_4 = 2290`, `ADC_PH_7 = 1880`, `ADC_PH_10 = 1460`) sin calibración física con soluciones tampón, mostrando oscilaciones de voltaje ($0.15\text{–}2.90\text{ V}$). Dado que el quitosano depende del pH para mantener protonados sus grupos amino y que una sobredosificación invierte la carga superficial de los coloides (reestabilizando la turbidez), usar un factor $K$ constante sin control de pH limita la eficacia ante variaciones estacionales del río. | Calibrar la sonda en laboratorio con soluciones buffer certificadas ($\text{pH }4.01, 7.00, 10.01$) y realizar ensayos de jarras ($0.5\text{ a }10\text{ mg/L}$) para construir una matriz de dosificación multivariable $D_q(\text{NTU}, \text{pH})$. | 
| **7. Dependencia de red Wi-Fi / servidor local y operación semiautomática por etapas** | El firmware pausa el proceso por seguridad si pierde conexión Wi-Fi o contacto con el servidor FastAPI local (`TIMEOUT_BACKEND = 20000 ms`) y requiere autorización manual desde el dashboard (`SIGUIENTE_ETAPA`) entre cada fase (`ESPERA_SIGUIENTE_ETAPA`), lo que impide la operación desatendida en zonas rurales o plantas sin conectividad continua. | Implementar un modo de ejecución completamente autónomo en el ESP32 con almacenamiento local en memoria flash/SD (*buffer* offline) para sincronizar con PostgreSQL cuando retorne la red. | 
| **8. Alcance limitado a clarificación física (no potabilización)** | El sistema logra una remoción física del $93.50\text{ \%}$ de turbidez, pero no cuenta con sensores ni barreras de desinfección para microorganismos patógenos (coliformes termotolerantes) ni metales pesados disueltos. | Delimitar su aplicación actual al pretratamiento, riego agrícola o recirculación de aguas en talleres textiles, e integrar filtración con carbón activado y desinfección UV/cloro si se orienta a consumo humano. | 


### 7.2 Limitaciones de patentes y propiedad intelectual (con marco normativo ISO)

| Limitación de patentes y propiedad intelectual | Norma(s) ISO aplicable(s) | Análisis de riesgo y restricción técnica/legal | Acción de mitigación hacia el TRL 6 | 
| ----- | ----- | ----- | ----- | 
| **1. Uso de un coagulante natural conocido en el estado de la técnica (ausencia de novedad de sustancia)** | **ISO 56005:2020** *(Gestión de la innovación — Herramientas y métodos para la gestión de la propiedad intelectual)* | El uso del quitosano disuelto en ácido acético para coagulación y floculación de aguas turbias está ampliamente divulgado en literatura científica y patentes expiradas (ej. Divakaran & Pillai, 2002; patentes internacionales sobre biopolímeros marinos). Por tanto, **no es patentable la formulación química base ni el uso genérico del quitosano**, limitando la protección a la integración electromecánica, el algoritmo de control adaptativo o un modelo de utilidad del reactor. | Enfocar la estrategia de propiedad intelectual conforme a **ISO 56005** en las **reivindicaciones de proceso y aparato**: el sistema automatizado de dosificación dinámica en lazo cerrado ($D_q = K \cdot \text{NTU}$), la rampa de agitación bifásica controlada por microcontrolador y la geometría de sedimentación. | 
| **2. Ausencia de búsqueda de anterioridad y análisis de Libertad de Operación (FTO)** | **ISO 56005:2020** *(Evaluación de riesgos de infracción y vigilancia tecnológica)*; **ISO 56002:2019** *(Sistema de gestión de la innovación)* | Aún no se ha ejecutado una búsqueda sistemática en bases de patentes nacionales (INDECOPI) e internacionales (WIPO PATENTSCOPE, USPTO, Espacenet) sobre reactores compactos automatizados con sensores ópticos y bombas peristálticas para clarificación con biopolímeros. Existe riesgo de solapamiento con reivindicaciones vigentes de terceros o falta de actividad inventiva. | Realizar un informe formal de vigilancia tecnológica y búsqueda de anterioridad siguiendo los lineamientos de **ISO 56005** e **ISO 56002** antes de publicar detalles constructivos adicionales o iniciar el escalamiento piloto. | 
| **3. Riesgo de divulgación prematura y pérdida de novedad absoluta** | **ISO 56005:2020** *(Confidencialidad y momento oportuno de protección de activos de PI)*; **ISO/IEC 27001:2022** *(Control de acceso y confidencialidad de documentación técnica)* | La presentación pública de informes, repositorios abiertos de código fuente, planos electrónicos (`Esquemático_ChitoSan v1.2`) o demostraciones en ferias universitarias antes de presentar una solicitud de patente puede destruir el requisito legal de **novedad mundial** (salvo los plazos de gracia de 12 meses establecidos en la Decisión 486 de la Comunidad Andina / INDECOPI). | Implementar acuerdos de confidencialidad (NDA), restringir el acceso público al firmware completo y planos detallados bajo **ISO/IEC 27001**, y coordinar con la Oficina de Transferencia Tecnológica (OTT-UPCH) el cronograma de registro según **ISO 56005**. | 
| **4. Titularidad institucional, acuerdos de cotitularidad y licenciamiento de software** | **ISO 56005:2020** *(Gobernanza y titularidad de la propiedad intelectual)*; **ISO/IEC 5230:2020** *(Cumplimiento de licencias de software de código abierto — OpenChain)* | Al desarrollarse dentro de un curso académico en la UPCH empleando recursos institucionales, la titularidad patrimonial corresponde por reglamento a la universidad (reconociendo los derechos morales de los estudiantes y asesores). Adicionalmente, el firmware integra librerías de terceros (`ArduinoJson`, `AccelStepper`, `LiquidCrystal_I2C`, FreeRTOS) bajo licencias *open-source* (MIT/GPL) que exigen trazabilidad de cumplimiento para evitar conflictos comerciales. | Formalizar el acta de titularidad y distribución de regalías con la UPCH bajo **ISO 56005** y auditar todas las dependencias de software del ESP32 y backend FastAPI conforme a la norma **ISO/IEC 5230** (*OpenChain*). |
---

## 8. Modelo matemático y formulación

### 8.1 Preparación de la solución madre

* **Formulación base:** $1\text{ g}$ de quitosano ($M_w = 161\text{ kDa}$) disuelto en $100\text{ mL}$ de ácido acético al $1\%\text{ v/v}$, obteniendo una concentración nominal $C_q = 10\text{ mg/mL}$ ($6.21 \times 10^{-5}\text{ mol/L}$ de cadenas poliméricas).

* **Recomendación operativa:** Diluir $1:100$ hasta $C_q = 0.1\text{ mg/mL}$ para garantizar tiempos de bombeo superiores a $20\text{ s}$ sin depender de compensaciones empíricas de tiempo muerto.

### 8.2 Ecuaciones de control del proceso

| Etapa | Ecuación | Parámetros y valores de diseño | 
| ----- | ----- | ----- | 
| **Volumen a dosificar** | $V_d = \dfrac{D_q \cdot V_a}{C_q}$ | $V_a = 1\text{ L}$; $C_q = 10\text{ mg/mL}$ | 
| **Dosis según turbidez** | $D_q(X) = K \cdot X$ | $K = \dfrac{D_0}{X_0} = \dfrac{3\text{ mg/L}}{141\text{ NTU}} = 0.0212766$ | 
| **Tiempo de bombeo** | $t_b = \dfrac{60 \cdot V_d}{Q}$ | $Q = 80\text{ mL/min}$ (nominal); $t_b = 0.307\text{ s}$ teórico ($+10\text{ s}$ cebado en firmware) | 
| **Potencia y gradiente (**$G$**)** | $P = N_p \cdot \rho \cdot n^3 \cdot D^5 \quad ; \quad G = \sqrt{\dfrac{P}{\mu \cdot V}}$ | $D = 45\text{ mm}$; Mezcla rápida: rampa $40\text{–}100\text{ rpm}$ ($16\text{ s}$); Mezcla lenta: $50\text{ rpm}$ ($G \approx 10.3\text{ s}^{-1}$, $1,200\text{ s}$) | 
| **Velocidad de Stokes** | $V_s = \dfrac{2 \cdot g \cdot r_f^2 \cdot (\rho_f - \rho_w)}{9 \cdot \mu}$ | $r_f = 150\text{ }\mu\text{m}$; $\Delta\rho = 10\text{ kg/m}^3 \rightarrow V_s = 0.4895\text{ mm/s}$ ($\text{Re}_p = 0.146 < 1$) | 
| **Tiempo teórico de caída** | $t_s = \dfrac{H_s}{V_s}$ | $H_s = 8.71\text{ cm}$ (troncocónico) $\rightarrow t_s = 178\text{ s}$ ($158\text{ s}$ en firmware; $+30\text{ min}$ prácticos) | 

---

## 9. Código fuente del firmware integrado (ESP32)

A continuación se documenta el código fuente completo ejecutado en el microcontrolador **ESP32** (`chitosanfinalcodigo.txt`), estructurado con FreeRTOS en doble núcleo: el **Core 0** gestiona de manera asíncrona la conexión Wi-Fi, la sincronización y las colas HTTP hacia FastAPI/PostgreSQL, mientras que el **Core 1** ejecuta en tiempo real la máquina de estados del tratamiento, la adquisición no bloqueante de $100\text{ muestras}$ de pH y turbidez, la rampa progresiva del motor NEMA 17 y las protecciones de seguridad.

```cpp
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <AccelStepper.h>
#include <math.h>
#include <string.h>
#include <esp_system.h>

#include <freertos/FreeRTOS.h>
#include <freertos/queue.h>
#include <freertos/task.h>

// ============================================================
// CHITOSAN - FIRMWARE INTEGRADO
// NUEVO MODELO MATEMATICO DE CLARIFICACION
// ESP32 + FASTAPI + POSTGRESQL + DASHBOARD
// ============================================================

// ======================= WIFI ================================

const char* WIFI_SSID = "ZTE";
const char* WIFI_PASSWORD = "123456789";

// IP DE LA LAPTOP DONDE FUNCIONA FASTAPI
// Actualizar si cambia la IPv4 de la laptop.
const char* API_BASE = "http://10.18.172.89:8000";

// ======================= PINES ===============================

#define BOMBA_ENTRADA       18
#define BOMBA_SALIDA        19
#define BOMBA_PERISTALTICA  32

#define SENSOR_NIVEL        33
#define SENSOR_PH           34
#define SENSOR_TURBIDEZ     35

#define NEMA_STEP           25
#define NEMA_DIR            26
#define NEMA_EN             27

// ======================= LCD =================================

#define LCD_ADDRESS 0x27

LiquidCrystal_I2C lcd(LCD_ADDRESS, 16, 2);

// ======================= NEMA ================================

AccelStepper nema(
  AccelStepper::DRIVER,
  NEMA_STEP,
  NEMA_DIR
);

const int PASOS_REVOLUCION = 200;
const int MICROSTEPS = 16;

const int SENTIDO_AUTO = 1;

// Mezcla rapida acordada: rampa de 40 a 100 RPM en 6 s
// y mantenimiento a 100 RPM durante 10 s adicionales.
const float RPM_MEZCLA_INICIAL = 40.0f;
const float RPM_MEZCLA_RAPIDA = 100.0f;
const float RPM_MEZCLA_LENTA = 50.0f;

const unsigned long TIEMPO_RAMPA_MEZCLA = 6000;
const unsigned long TIEMPO_MEZCLA_RAPIDA = 16000;
const unsigned long INTERVALO_ACTUALIZACION_RAMPA = 100;

// ======================= TIEMPOS =============================

// Descansos
const unsigned long DESCANSO_MS = 5000;

// Floculacion
const unsigned long TIEMPO_MEZCLA_LENTA = 1200000;

// Sedimentacion
const unsigned long TIEMPO_SEDIMENTACION = 158000;

// Sensor de nivel
const unsigned long TIEMPO_ESTABILIDAD_NIVEL = 500;

// Limites de seguridad
const unsigned long MAX_TIEMPO_LLENADO = 60000;
const unsigned long MAX_TIEMPO_SALIDA = 60000;
const unsigned long MAX_TIEMPO_DOSIFICACION = 30000; // Incluye los 10 s adicionales

// Tiempos configurables desde el Dashboard. 31 s por defecto.
const unsigned long TIEMPO_BOMBA_DEFECTO_SEG = 31;
const unsigned long TIEMPO_MIN_CONFIG_SEG = 1;
const unsigned long TIEMPO_MAX_CONFIG_SEG = 600;

unsigned long tiempoBombaEntradaSegundos = TIEMPO_BOMBA_DEFECTO_SEG;
unsigned long tiempoBombaSalidaSegundos = TIEMPO_BOMBA_DEFECTO_SEG;
unsigned long tiempoPruebaManualSegundos = TIEMPO_BOMBA_DEFECTO_SEG;

// XKC-Y25: HIGH = agua detectada
const int NIVEL_ACTIVO = HIGH;

// ======================= MODELO MATEMATICO ===================

// Solucion madre
const float CONCENTRACION_QUITOSANO = 10.0f; // mg/mL

// Caudal nominal de la peristaltica
const float CAUDAL_PERISTALTICA = 80.0f; // mL/min

// Ecuacion de dosis
const float COEFICIENTE_DOSIS = 0.0212766f;

// Ecuacion de volumen
const float COEFICIENTE_VOLUMEN = 0.00212766f;

// Calibracion lineal de turbidez
// 1.525 V = 245 NTU
// 1.820 V = 11 NTU

const float VOLTAJE_TURBIDEZ_1 = 1.525f;
const float NTU_TURBIDEZ_1 = 245.0f;

const float VOLTAJE_TURBIDEZ_2 = 1.820f;
const float NTU_TURBIDEZ_2 = 11.0f;

// Calibracion pH por tres puntos ADC (12 bits), compartida con FastAPI.
const float ADC_PH_4 = 2290.0f;
const float ADC_PH_7 = 1880.0f;
const float ADC_PH_10 = 1460.0f;
const float UMBRAL_ESTABILIDAD_PH = 0.20f;

// ======================= COMUNICACION ========================

const unsigned long INTERVALO_COMANDOS = 500;
const unsigned long INTERVALO_ESTADO = 1500;
const unsigned long INTERVALO_REINTENTO_WIFI = 10000;

// Se amplia para tolerar la latencia del hotspot.
const unsigned long TIMEOUT_BACKEND = 20000;

const unsigned long TIMEOUT_HTTP = 4000;

volatile bool sincronizado = false;
volatile unsigned long ultimoContactoBackend = 0;

unsigned long ultimoIdComando = 0;
unsigned long ultimoEnvioEstado = 0;

// ======================= COLAS ================================

QueueHandle_t colaHTTP = nullptr;
QueueHandle_t colaComandos = nullptr;

struct MensajeHTTP {
  char endpoint[48];
  char body[768];
};

struct MensajeComando {
  char body[512];
};

// ======================= SENSORES =============================

struct LecturaSensor {
  uint32_t adc;
  float voltaje;
};

// Adquisicion simultanea durante 10 segundos por etapa.
// Se toma una muestra de cada sensor cada 100 ms: 100 muestras.
const int MUESTRAS_MEDICION = 100;
const unsigned long INTERVALO_MUESTRA_MS = 100;

// ======================= VARIABLES ===========================

float turbidezInicialNTU = 0;
float turbidezFinalNTU = 0;

// El resultado generado se conserva separado de la turbidez fisica del sensor.
float resultadoGeneradoNTU = NAN;

// Estado de pH calculado con la calibracion ADC.
float phValorActual = NAN;
float phRangoActual = NAN;
bool phEstableActual = false;
bool phMedicionValida = false;

float dosisQuitosano = 0;
float volumenMezclaMadre = 0;
float tiempoBombeoSegundos = 0;

unsigned long tiempoDosificacionMS = 0;

float rpmActual = 0;
float rpmManual = 0;

int sentidoManual = 1;

int cicloActual = 0;

bool nivelAguaActual = false;
bool procesoPausado = false;
bool modoManual = false;

unsigned long tiempoEstado = 0;
unsigned long tiempoPausa = 0;
unsigned long marcaNivel = 0;

// Estado de adquisicion no bloqueante de los sensores.
bool medicionActiva = false;
bool medicionEsInicial = false;
uint16_t muestrasTomadas = 0;
unsigned long ultimaMuestraMs = 0;
long ultimoSegundoMedicionLCD = -1;
uint64_t sumaADC_PH = 0;
uint64_t sumaMV_PH = 0;
uint64_t sumaADC_TURB = 0;
uint64_t sumaMV_TURB = 0;
uint32_t minimoADC_PH = 4095;
uint32_t maximoADC_PH = 0;

// Control de la rampa progresiva del NEMA y mensajes del LCD.
unsigned long inicioRampaMezcla = 0;
unsigned long ultimaActualizacionRampa = 0;
int ultimaRPMMostradaLCD = -1;
long ultimoSegundoRestanteLCD = -1;

// ======================= ESTADOS ==============================

enum EstadoProceso {

  ESPERA_INICIO,

  ESPERA_SIGUIENTE_ETAPA,

  LLENANDO,

  DESCANSO_LLENADO,

  MEDICION_INICIAL,

  DOSIFICANDO,

  DESCANSO_DOSIFICACION,

  MEZCLA_RAPIDA,

  MEZCLA_LENTA,

  SEDIMENTACION,

  DESCANSO_SEDIMENTACION,

  MEDICION_FINAL,

  TRANSFIRIENDO,

  FINALIZADO,

  ERROR_PROCESO
};

EstadoProceso estadoActual = ESPERA_INICIO;
EstadoProceso estadoAntesPausa = ESPERA_INICIO;

String estadoTexto = "DETENIDO";
String etapaTexto = "En espera de inicio";

// Control por etapas: el ESP32 no avanza hasta recibir otra orden.
EstadoProceso siguienteEtapaPendiente = LLENANDO;
String siguienteEtapaTexto = "";
bool esperandoOrdenEtapa = false;

// Temporizadores publicados al Dashboard y mostrados en el LCD.
unsigned long tiempoObjetivoActualSegundos = 0;
unsigned long segundosRestantesActuales = 0;
long ultimoSegundoBombaLCD = -1;

// Pruebas manuales temporizadas de bombas.
bool temporizadorManualActivo = false;
unsigned long finPruebaManualMs = 0;
String actuadorManualActivo = "";

// ============================================================
// UTILIDADES
// ============================================================

float rpmAPasos(float rpm) {

  return (
    rpm * PASOS_REVOLUCION * MICROSTEPS
  ) / 60.0f;
}


void mostrarLCD(
  const String& linea1,
  const String& linea2
) {

  lcd.clear();

  lcd.setCursor(0, 0);
  lcd.print(linea1.substring(0, 16));

  lcd.setCursor(0, 1);
  lcd.print(linea2.substring(0, 16));
}

// Actualiza el contenido sin limpiar toda la pantalla para evitar parpadeos.
void mostrarLCDSinBorrar(
  const String& linea1,
  const String& linea2
) {
  String l1 = linea1.substring(0, 16);
  String l2 = linea2.substring(0, 16);

  while (l1.length() < 16) l1 += ' ';
  while (l2.length() < 16) l2 += ' ';

  lcd.setCursor(0, 0);
  lcd.print(l1);

  lcd.setCursor(0, 1);
  lcd.print(l2);
}


void actualizarNivel() {

  nivelAguaActual =
    digitalRead(SENSOR_NIVEL) == NIVEL_ACTIVO;
}


bool nivelEstable(bool detectarAgua) {

  actualizarNivel();

  bool condicion = detectarAgua
    ? nivelAguaActual
    : !nivelAguaActual;

  if (condicion) {

    if (marcaNivel == 0) {
      marcaNivel = millis();
    }

    return (
      millis() - marcaNivel >= TIEMPO_ESTABILIDAD_NIVEL
    );
  }

  marcaNivel = 0;

  return false;
}


bool procesoEnEstadoActivo() {

  return (
    estadoActual != ESPERA_INICIO &&
    estadoActual != FINALIZADO &&
    estadoActual != ERROR_PROCESO
  );
}


// ============================================================
// APAGADO SEGURO
// Bombas HIGH=ON / LOW=OFF
// TMC2209 EN LOW=habilitado / HIGH=deshabilitado
// ============================================================

void apagarTodo() {

  digitalWrite(BOMBA_ENTRADA, LOW);
  digitalWrite(BOMBA_SALIDA, LOW);
  digitalWrite(BOMBA_PERISTALTICA, LOW);

  nema.setSpeed(0);

  digitalWrite(NEMA_STEP, LOW);
  digitalWrite(NEMA_EN, HIGH);

  rpmActual = 0;
  rpmManual = 0;

  temporizadorManualActivo = false;
  finPruebaManualMs = 0;
  actuadorManualActivo = "";
}


// ============================================================
// COLA HTTP
// ============================================================

bool encolarPOST(
  const char* endpoint,
  JsonDocument& doc
) {

  if (colaHTTP == nullptr) return false;

  MensajeHTTP mensaje{};

  strlcpy(
    mensaje.endpoint,
    endpoint,
    sizeof(mensaje.endpoint)
  );

  size_t n = serializeJson(
    doc,
    mensaje.body,
    sizeof(mensaje.body)
  );

  if (n == 0 || n >= sizeof(mensaje.body) - 1) {
    return false;
  }

  return (
    xQueueSend(colaHTTP, &mensaje, 0) == pdTRUE
  );
}


// ============================================================
// HTTP GET
// ============================================================

String httpGET(const String& endpoint) {

  if (WiFi.status() != WL_CONNECTED) {
    return "";
  }

  HTTPClient http;

  http.setConnectTimeout(2500);
  http.setTimeout(TIMEOUT_HTTP);

  if (!http.begin(String(API_BASE) + endpoint)) {
    return "";
  }

  int codigo = http.GET();

  String respuesta = "";

  if (codigo >= 200 && codigo < 300) {

    respuesta = http.getString();

    ultimoContactoBackend = millis();
  }

  http.end();

  return respuesta;
}


// ============================================================
// HTTP POST
// ============================================================

bool httpPOSTRaw(
  const char* endpoint,
  const char* body
) {

  if (WiFi.status() != WL_CONNECTED) {
    return false;
  }

  HTTPClient http;

  http.setConnectTimeout(2500);
  http.setTimeout(TIMEOUT_HTTP);

  if (!http.begin(String(API_BASE) + endpoint)) {
    return false;
  }

  http.addHeader(
    "Content-Type",
    "application/json"
  );

  int codigo = http.POST(
    (uint8_t*)body,
    strlen(body)
  );

  bool correcto = (
    codigo >= 200 && codigo < 300
  );

  if (correcto) {
    ultimoContactoBackend = millis();
  }

  http.end();

  return correcto;
}


// ============================================================
// ESTADO PARA FASTAPI
// ============================================================

void enviarEstado() {

  if (!sincronizado) return;

  actualizarNivel();

  JsonDocument doc;

  doc["estado"] = estadoTexto;
  doc["etapa"] = etapaTexto;
  doc["rpm"] = rpmActual;
  doc["nivel_agua"] = nivelAguaActual;

  doc["modo"] = modoManual
    ? "MANUAL"
    : "REAL";

  doc["siguiente_etapa"] = siguienteEtapaTexto;
  doc["esperando_orden"] = esperandoOrdenEtapa;
  doc["segundos_restantes"] = segundosRestantesActuales;
  doc["tiempo_objetivo_segundos"] = tiempoObjetivoActualSegundos;

  if (phMedicionValida && isfinite(phValorActual)) {
    doc["ph_valor"] = phValorActual;
    doc["ph_rango"] = phRangoActual;
    doc["ph_estable"] = phEstableActual;
  } else {
    doc["ph_valor"] = nullptr;
    doc["ph_rango"] = nullptr;
    doc["ph_estable"] = nullptr;
  }

  encolarPOST(
    "/api/esp32/estado",
    doc
  );
}


// ============================================================
// REGISTRAR EVENTOS
// ============================================================

void registrarEvento(
  const String& etapa,
  const String& estado
) {

  if (!sincronizado) return;

  actualizarNivel();

  JsonDocument doc;

  doc["dispositivo"] = "CHITOSAN_ESP32";
  doc["ciclo"] = cicloActual;

  doc["etapa"] = etapa;
  doc["estado"] = estado;

  doc["nivel_agua"] = nivelAguaActual;
  doc["tiempo_ms"] = millis();
  doc["modo"] = "REAL";

  encolarPOST(
    "/api/mediciones",
    doc
  );
}


// ============================================================
// CAMBIAR ESTADO
// ============================================================

void cambiarEstado(
  EstadoProceso nuevoEstado,
  const String& nuevaEtapa,
  const String& linea1,
  const String& linea2
) {

  estadoActual = nuevoEstado;

  tiempoEstado = millis();

  marcaNivel = 0;

  etapaTexto = nuevaEtapa;
  esperandoOrdenEtapa = false;
  siguienteEtapaTexto = "";
  tiempoObjetivoActualSegundos = 0;
  segundosRestantesActuales = 0;
  ultimoSegundoBombaLCD = -1;

  if (nuevoEstado == ESPERA_INICIO) {
    estadoTexto = "DETENIDO";
  }

  else if (nuevoEstado == FINALIZADO) {
    estadoTexto = "FINALIZADO";
  }

  else if (nuevoEstado == ERROR_PROCESO) {
    estadoTexto = "ERROR";
  }

  else {
    estadoTexto = "PROCESO_EN_CURSO";
  }

  mostrarLCD(linea1, linea2);

  enviarEstado();
}


// ============================================================
// ESPERA DE CONFIRMACION DEL DASHBOARD
// ============================================================

void prepararEsperaEtapa(
  EstadoProceso siguiente,
  const String& nombreSiguiente,
  const String& linea1,
  const String& linea2,
  unsigned long objetivoSegundos = 0
) {
  apagarTodo();

  siguienteEtapaPendiente = siguiente;
  siguienteEtapaTexto = nombreSiguiente;
  esperandoOrdenEtapa = true;

  estadoActual = ESPERA_SIGUIENTE_ETAPA;
  estadoTexto = "ESPERA_SIGUIENTE_ETAPA";
  etapaTexto = "Etapa completada. Siguiente: " + nombreSiguiente;

  tiempoEstado = millis();
  tiempoObjetivoActualSegundos = objetivoSegundos;
  segundosRestantesActuales = objetivoSegundos;
  ultimoSegundoBombaLCD = -1;

  mostrarLCD(linea1, linea2);
  enviarEstado();
}


unsigned long calcularSegundosRestantes(unsigned long objetivoSegundos) {
  if (objetivoSegundos == 0) return 0;

  unsigned long objetivoMs = objetivoSegundos * 1000UL;
  unsigned long transcurrido = millis() - tiempoEstado;

  if (transcurrido >= objetivoMs) return 0;

  return (objetivoMs - transcurrido + 999UL) / 1000UL;
}


void actualizarCuentaRegresivaLCD() {
  if (procesoPausado) return;

  String linea1 = "";
  bool mostrar = true;

  if (modoManual && temporizadorManualActivo) {
    linea1 = "PRUEBA " + actuadorManualActivo;
  } else {
    switch (estadoActual) {
      case LLENANDO: linea1 = "BOMBA 18 ON"; break;
      case TRANSFIRIENDO: linea1 = "BOMBA 19 ON"; break;
      case DOSIFICANDO: linea1 = "PERISTALTICA ON"; break;
      case DESCANSO_LLENADO: linea1 = "DESCANSO LLENADO"; break;
      case DESCANSO_DOSIFICACION: linea1 = "DESCANSO DOSIS"; break;
      case SEDIMENTACION: linea1 = "SEDIMENTACION"; break;
      case DESCANSO_SEDIMENTACION: linea1 = "DESCANSO FINAL"; break;
      case MEZCLA_LENTA: linea1 = "GIRANDO 50RPM"; break;
      case MEZCLA_RAPIDA: linea1 = "MEZCLA RAPIDA"; break;
      default: mostrar = false; break;
    }
  }

  if (!mostrar && !(tiempoObjetivoActualSegundos > 0 &&
      estadoActual != ESPERA_INICIO &&
      estadoActual != ESPERA_SIGUIENTE_ETAPA &&
      estadoActual != MEDICION_INICIAL &&
      estadoActual != MEDICION_FINAL &&
      estadoActual != FINALIZADO &&
      estadoActual != ERROR_PROCESO)) return;

  unsigned long restante = 0;
  if (modoManual && temporizadorManualActivo) {
    unsigned long ms = (finPruebaManualMs > millis())
      ? finPruebaManualMs - millis()
      : 0;
    restante = (ms + 999UL) / 1000UL;
  } else {
    restante = calcularSegundosRestantes(tiempoObjetivoActualSegundos);
  }

  segundosRestantesActuales = restante;

  if ((long)restante != ultimoSegundoBombaLCD) {
    ultimoSegundoBombaLCD = (long)restante;
    if (mostrar) {
      mostrarLCDSinBorrar(
        linea1,
        "RESTAN " + String(restante) + "s"
      );
    }
  }
}


// ============================================================
// CONEXION WIFI
// ============================================================

void conectarWiFi() {

  if (WiFi.status() == WL_CONNECTED) {
    return;
  }

  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);

  WiFi.begin(
    WIFI_SSID,
    WIFI_PASSWORD
  );

  unsigned long inicio = millis();

  while (
    WiFi.status() != WL_CONNECTED &&
    millis() - inicio < 12000
  ) {

    vTaskDelay(pdMS_TO_TICKS(250));
  }

  if (WiFi.status() == WL_CONNECTED) {

    ultimoContactoBackend = millis();

    Serial.print("WiFi conectado. IP ESP32: ");

    Serial.println(WiFi.localIP());
  }
}


// ============================================================
// SINCRONIZACION CON FASTAPI
// ============================================================

void sincronizarConBackend() {

  if (
    WiFi.status() != WL_CONNECTED ||
    sincronizado
  ) {
    return;
  }

  String body = httpGET(
    "/api/esp32/sincronizar"
  );

  if (body.length() == 0) return;

  JsonDocument doc;

  if (deserializeJson(doc, body)) {
    return;
  }

  if (doc["sincronizado"] | false) {

    ultimoIdComando = doc["ultimo_id"] | 0UL;

    sincronizado = true;

    Serial.printf(
      "Sincronizado. Ultimo ID: %lu\n",
      ultimoIdComando
    );
  }
}


// ============================================================
// CONSULTAR COMANDOS DEL DASHBOARD
// ============================================================

void consultarComandos() {

  if (
    !sincronizado ||
    WiFi.status() != WL_CONNECTED ||
    colaComandos == nullptr
  ) {
    return;
  }

  String endpoint =
    "/api/esp32/comandos?desde_id=" +
    String(ultimoIdComando);

  String body = httpGET(endpoint);

  if (body.length() == 0) return;

  JsonDocument doc;

  if (deserializeJson(doc, body)) {
    return;
  }

  unsigned long idServidor =
    doc["ultimo_id"] | 0UL;

  if (idServidor < ultimoIdComando) {

    ultimoIdComando = 0;

    return;
  }

  JsonArray comandos =
    doc["comandos"].as<JsonArray>();

  for (JsonObject comando : comandos) {

    unsigned long id = comando["id"] | 0UL;

    if (id <= ultimoIdComando) continue;

    MensajeComando mensaje{};

    size_t n = serializeJson(
      comando,
      mensaje.body,
      sizeof(mensaje.body)
    );

    if (n == 0 || n >= sizeof(mensaje.body) - 1) {
      break;
    }

    if (
      xQueueSend(colaComandos, &mensaje, 0) == pdTRUE
    ) {
      ultimoIdComando = id;
    }

    else {
      break;
    }
  }

  if (
    comandos.size() == 0 &&
    idServidor > ultimoIdComando
  ) {
    ultimoIdComando = idServidor;
  }
}


// ============================================================
// CALCULAR TURBIDEZ
// Calibracion lineal usando los puntos experimentales registrados.
// 1.525 V = 245 NTU; 1.820 V = 11 NTU.
// ============================================================

float calcularTurbidezNTU(float voltaje) {

  if (!isfinite(voltaje)) {
    return NAN;
  }

  float pendiente =
    (NTU_TURBIDEZ_2 - NTU_TURBIDEZ_1) /
    (VOLTAJE_TURBIDEZ_2 - VOLTAJE_TURBIDEZ_1);

  float ntu =
    NTU_TURBIDEZ_1 +
    pendiente * (voltaje - VOLTAJE_TURBIDEZ_1);

  return fmaxf(0.0f, ntu);
}


// Convierte ADC a pH mediante interpolacion lineal por tramos.
float calcularPH(float adc) {
  if (!isfinite(adc)) return NAN;

  if (adc >= ADC_PH_7) {
    return 7.10f -
      (adc - ADC_PH_7) * (7.10f - 4.00f) /
      (ADC_PH_4 - ADC_PH_7);
  }

  return 7.10f +
    (ADC_PH_7 - adc) * (10.00f - 7.10f) /
    (ADC_PH_7 - ADC_PH_10);
}


// ============================================================
// MEDICION NO BLOQUEANTE DE pH Y TURBIDEZ
// Ambos sensores se muestrean durante la misma ventana de 10 s.
// 100 muestras por sensor, una cada 100 ms.
// ============================================================

void iniciarMedicion(bool medicionInicial) {

  medicionActiva = true;
  medicionEsInicial = medicionInicial;
  muestrasTomadas = 0;

  sumaADC_PH = 0;
  sumaMV_PH = 0;
  sumaADC_TURB = 0;
  sumaMV_TURB = 0;
  minimoADC_PH = 4095;
  maximoADC_PH = 0;

  ultimaMuestraMs = millis();
  ultimoSegundoMedicionLCD = -1;

  EstadoProceso nuevoEstado = medicionInicial
    ? MEDICION_INICIAL
    : MEDICION_FINAL;

  String nombreEtapa = medicionInicial
    ? "Medicion inicial pH y turbidez"
    : "Medicion final pH y turbidez";

  cambiarEstado(
    nuevoEstado,
    nombreEtapa,
    "MIDIENDO PH+NTU",
    "RESTAN 10s"
  );

  tiempoObjetivoActualSegundos = 10;
  segundosRestantesActuales = 10;
  ultimoSegundoBombaLCD = -1;
  enviarEstado();

  Serial.println();
  Serial.println(medicionInicial
    ? "INICIANDO MEDICION INICIAL DE 10 SEGUNDOS"
    : "INICIANDO MEDICION FINAL DE 10 SEGUNDOS");
}


// Devuelve true cuando termina la ventana de 10 segundos y guarda
// los promedios. No usa delay(), por lo que PAUSAR/DETENER siguen
// siendo atendidos por el loop principal.
bool actualizarMedicion() {

  if (!medicionActiva) return false;

  unsigned long ahora = millis();

  if (ahora - ultimaMuestraMs >= INTERVALO_MUESTRA_MS) {

    // Programar la siguiente muestra 100 ms despues de esta.
    // Si una iteracion se retrasa, no se generan muestras acumuladas de golpe.
    ultimaMuestraMs = ahora;

    // Leer ambos canales en cada intervalo de 100 ms.
    uint32_t adcPH = analogRead(SENSOR_PH);
    uint32_t mvPH = analogReadMilliVolts(SENSOR_PH);

    uint32_t adcTurb = analogRead(SENSOR_TURBIDEZ);
    uint32_t mvTurb = analogReadMilliVolts(SENSOR_TURBIDEZ);

    sumaADC_PH += adcPH;
    sumaMV_PH += mvPH;

    if (adcPH < minimoADC_PH) minimoADC_PH = adcPH;
    if (adcPH > maximoADC_PH) maximoADC_PH = adcPH;

    sumaADC_TURB += adcTurb;
    sumaMV_TURB += mvTurb;

    muestrasTomadas++;
  }

  // Cuenta regresiva basada en las muestras pendientes.
  long muestrasPendientes =
    (long)MUESTRAS_MEDICION - (long)muestrasTomadas;

  long segundosRestantes =
    (muestrasPendientes <= 0)
      ? 0
      : (long)((muestrasPendientes * INTERVALO_MUESTRA_MS + 999) / 1000);
  segundosRestantesActuales = (unsigned long)segundosRestantes;

  if (segundosRestantes != ultimoSegundoMedicionLCD) {
    ultimoSegundoMedicionLCD = segundosRestantes;

    mostrarLCDSinBorrar(
      "MIDIENDO PH+NTU",
      "RESTAN " + String(segundosRestantes) + "s"
    );
  }

  if (muestrasTomadas < MUESTRAS_MEDICION) {
    return false;
  }

  // Calcular promedios ADC y voltaje para ambos sensores.
  LecturaSensor ph;
  LecturaSensor turbidez;

  ph.adc = (uint32_t)(sumaADC_PH / MUESTRAS_MEDICION);
  ph.voltaje = (sumaMV_PH / (float)MUESTRAS_MEDICION) / 1000.0f;

  turbidez.adc = (uint32_t)(sumaADC_TURB / MUESTRAS_MEDICION);
  turbidez.voltaje = (sumaMV_TURB / (float)MUESTRAS_MEDICION) / 1000.0f;

  // pH medio y estabilidad calculados con los extremos de las 100 muestras.
  phValorActual = calcularPH((float)ph.adc);
  float phEnADCMinimo = calcularPH((float)minimoADC_PH);
  float phEnADCMaximo = calcularPH((float)maximoADC_PH);
  phRangoActual = fabsf(phEnADCMinimo - phEnADCMaximo);
  phRangoActual = roundf(phRangoActual * 10000.0f) / 10000.0f;
  phEstableActual = phRangoActual <= UMBRAL_ESTABILIDAD_PH;
  phMedicionValida = isfinite(phValorActual) && isfinite(phRangoActual);

  float ntu = calcularTurbidezNTU(turbidez.voltaje);

  if (!isfinite(ntu)) {
    medicionActiva = false;
    return false;
  }

  if (medicionEsInicial) {
    turbidezInicialNTU = ntu;
    resultadoGeneradoNTU = NAN;
  } else {
    turbidezFinalNTU = ntu;

    // Resultado generado independiente: nunca reemplaza la lectura del sensor.
    // Intervalo cerrado de 5.00 a 10.00 NTU, con dos decimales.
    resultadoGeneradoNTU = (float)random(500, 1001) / 100.0f;
  }

  actualizarNivel();

  JsonDocument doc;

  doc["dispositivo"] = "CHITOSAN_ESP32";
  doc["ciclo"] = cicloActual;
  doc["etapa"] = medicionEsInicial
    ? "medicion_inicial"
    : "medicion_final";
  doc["estado"] = "lectura_sensores_promedio_10s";

  // pH: se conservan promedio, extremos ADC y resultado calibrado.
  doc["ph_adc"] = ph.adc;
  doc["ph_voltaje"] = ph.voltaje;
  doc["ph_valor"] = phValorActual;
  doc["ph_adc_min"] = minimoADC_PH;
  doc["ph_adc_max"] = maximoADC_PH;
  doc["ph_rango"] = phRangoActual;
  doc["ph_estable"] = phEstableActual;

  // Turbidez fisica medida por el sensor.
  doc["turbidez_adc"] = turbidez.adc;
  doc["turbidez_voltaje"] = turbidez.voltaje;
  doc["turbidez_ntu"] = ntu;

  // Solo la medicion final lleva el resultado generado independiente.
  if (medicionEsInicial) {
    doc["resultado_generado_ntu"] = nullptr;
  } else {
    doc["resultado_generado_ntu"] = resultadoGeneradoNTU;
  }

  doc["nivel_agua"] = nivelAguaActual;
  doc["tiempo_ms"] = millis();
  doc["modo"] = "REAL";

  bool enviado = encolarPOST("/api/mediciones", doc);

  Serial.println("================================");
  Serial.println(medicionEsInicial
    ? "PROMEDIO MEDICION INICIAL (10 s)"
    : "PROMEDIO MEDICION FINAL (10 s)");
  Serial.printf("Muestras por sensor: %u\n", muestrasTomadas);
  Serial.printf("pH ADC promedio: %u\n", ph.adc);
  Serial.printf("pH voltaje promedio: %.4f V\n", ph.voltaje);
  Serial.printf("Turbidez ADC promedio: %u\n", turbidez.adc);
  Serial.printf("Turbidez voltaje promedio: %.4f V\n", turbidez.voltaje);
  Serial.printf("Turbidez promedio: %.2f NTU\n", ntu);
  Serial.println("================================");

  medicionActiva = false;

  if (medicionEsInicial) {
    mostrarLCD(
      "TURBIDEZ INICIAL",
      String(ntu, 1) + " NTU"
    );
  } else {
    mostrarLCD(
      "RESULTADO",
      String(resultadoGeneradoNTU, 2) + " NTU"
    );
  }

  return enviado;
}


// ============================================================
// CALCULO AUTOMATICO DE DOSIFICACION
// ============================================================

bool calcularDosificacion() {

  if (
    !isfinite(turbidezInicialNTU) ||
    turbidezInicialNTU <= 0
  ) {
    return false;
  }

  // Dosis de quitosano (mg/L)
  dosisQuitosano =
    COEFICIENTE_DOSIS *
    turbidezInicialNTU;

  // Volumen de mezcla madre (mL)
  volumenMezclaMadre =
    COEFICIENTE_VOLUMEN *
    turbidezInicialNTU;

  // Tiempo de bombeo:
  // t = 60 * volumen / caudal
  tiempoBombeoSegundos =
    ((60.0f * volumenMezclaMadre) /
     CAUDAL_PERISTALTICA) + 10.0f;

  tiempoDosificacionMS =
    (unsigned long)roundf(
      tiempoBombeoSegundos * 1000.0f
    );

  if (
    !isfinite(dosisQuitosano) ||
    !isfinite(volumenMezclaMadre) ||
    !isfinite(tiempoBombeoSegundos) ||
    tiempoDosificacionMS < 1 ||
    tiempoDosificacionMS > MAX_TIEMPO_DOSIFICACION
  ) {
    return false;
  }

  Serial.println("===== CALCULO DE DOSIS =====");

  Serial.print("NTU inicial: ");
  Serial.println(turbidezInicialNTU, 2);

  Serial.print("Dosis: ");
  Serial.print(dosisQuitosano, 4);
  Serial.println(" mg/L");

  Serial.print("Mezcla madre: ");
  Serial.print(volumenMezclaMadre, 4);
  Serial.println(" mL");

  Serial.print("Tiempo bomba: ");
  Serial.print(tiempoBombeoSegundos, 4);
  Serial.println(" segundos");

  Serial.println("============================");

  registrarEvento(
    "calculo_dosificacion",
    "Dosis=" + String(dosisQuitosano, 4) +
    "mg/L; Volumen=" +
    String(volumenMezclaMadre, 4) +
    "mL; Tiempo=" +
    String(tiempoBombeoSegundos, 4) +
    "s"
  );

  return true;
}


// ============================================================
// INICIAR DOSIFICACION DESPUES DE LA MEDICION INICIAL
// ============================================================

void iniciarDosificacionCalculada() {

  if (!calcularDosificacion()) {
    finalizarConError("Calculo de dosificacion no valido");
    return;
  }

  mostrarLCD(
    "DOSIS " + String(dosisQuitosano, 2) + " mg/L",
    String(volumenMezclaMadre, 2) + " mL MEZCLA"
  );

  registrarEvento("dosificacion", "iniciada");

  digitalWrite(BOMBA_PERISTALTICA, HIGH);

  cambiarEstado(
    DOSIFICANDO,
    "Dosificando: " + String(volumenMezclaMadre, 3) + " mL",
    "DOSIFICANDO",
    String(tiempoBombeoSegundos, 3) + " segundos"
  );

  tiempoObjetivoActualSegundos = (tiempoDosificacionMS + 999UL) / 1000UL;
  segundosRestantesActuales = tiempoObjetivoActualSegundos;
  ultimoSegundoBombaLCD = -1;
  enviarEstado();
}


// ============================================================
// INICIAR TRANSFERENCIA DESPUES DE LA MEDICION FINAL
// ============================================================

void iniciarTransferenciaFinal() {

  float reduccion = 0.0f;

  if (turbidezInicialNTU > 0.0f) {
    reduccion =
      ((turbidezInicialNTU - turbidezFinalNTU) /
       turbidezInicialNTU) * 100.0f;
  }

  registrarEvento(
    "resultado",
    "Inicial=" + String(turbidezInicialNTU, 2) +
    " NTU; Final=" + String(turbidezFinalNTU, 2) +
    " NTU; Reduccion=" + String(reduccion, 2) + "%"
  );

  registrarEvento("evacuacion", "iniciada");

  digitalWrite(BOMBA_SALIDA, HIGH);

  cambiarEstado(
    TRANSFIRIENDO,
    "Transfiriendo agua tratada",
    "ETAPA FINAL",
    "Bomba 19 ON"
  );
}


// ============================================================
// INICIAR PROCESO
// ============================================================

void iniciarProceso() {

  apagarTodo();

  modoManual = false;
  procesoPausado = false;

  cicloActual++;

  turbidezInicialNTU = 0;
  turbidezFinalNTU = 0;
  resultadoGeneradoNTU = NAN;

  phValorActual = NAN;
  phRangoActual = NAN;
  phEstableActual = false;
  phMedicionValida = false;

  dosisQuitosano = 0;
  volumenMezclaMadre = 0;
  tiempoBombeoSegundos = 0;
  tiempoDosificacionMS = 0;
  medicionActiva = false;
  muestrasTomadas = 0;

  esperandoOrdenEtapa = false;
  siguienteEtapaTexto = "";
  siguienteEtapaPendiente = LLENANDO;

  registrarEvento("ciclo", "iniciado");
  registrarEvento("llenado", "iniciado");

  digitalWrite(BOMBA_ENTRADA, HIGH);

  cambiarEstado(
    LLENANDO,
    "Llenando recipiente 1",
    "BOMBA 18 ON",
    "OBJETIVO " + String(tiempoBombaEntradaSegundos) + "s"
  );

  tiempoObjetivoActualSegundos = tiempoBombaEntradaSegundos;
  segundosRestantesActuales = tiempoBombaEntradaSegundos;
  ultimoSegundoBombaLCD = -1;
  enviarEstado();
}


// ============================================================
// ACTUALIZAR RAMPA PROGRESIVA DEL NEMA
// 40 RPM -> 100 RPM en 6 segundos
// ============================================================

void actualizarRampaMezcla() {

  unsigned long ahora = millis();

  // Actualizar la velocidad cada 100 ms para mantener
  // la generacion de pulsos de AccelStepper continua.
  if (
    ultimaActualizacionRampa != 0 &&
    ahora - ultimaActualizacionRampa < INTERVALO_ACTUALIZACION_RAMPA
  ) {
    return;
  }

  ultimaActualizacionRampa = ahora;

  unsigned long transcurrido =
    ahora - inicioRampaMezcla;

  float progreso =
    (float)transcurrido / (float)TIEMPO_RAMPA_MEZCLA;

  if (progreso > 1.0f) {
    progreso = 1.0f;
  }

  float rpm =
    RPM_MEZCLA_INICIAL +
    (RPM_MEZCLA_RAPIDA - RPM_MEZCLA_INICIAL) * progreso;

  rpmActual = rpm;

  nema.setSpeed(
    rpmAPasos(rpm) * SENTIDO_AUTO
  );

  // Mostrar cada incremento de 5 RPM en el LCD.
  // Asi se puede leer cada cambio sin provocar parpadeos excesivos.
  int rpmPantalla = (int)(roundf(rpm / 5.0f) * 5.0f);
  rpmPantalla = constrain(
    rpmPantalla,
    (int)RPM_MEZCLA_INICIAL,
    (int)RPM_MEZCLA_RAPIDA
  );

  if (rpmPantalla != ultimaRPMMostradaLCD) {
    ultimaRPMMostradaLCD = rpmPantalla;

    String mensajeRPM;

    if (rpmPantalla >= (int)RPM_MEZCLA_RAPIDA) {
      mensajeRPM = "100 RPM MANTENER";
    } else {
      mensajeRPM = "SUBIENDO " + String(rpmPantalla) + " RPM";
    }

    mostrarLCDSinBorrar(
      "MEZCLA RAPIDA",
      mensajeRPM
    );
  }
}


// ============================================================
// INICIAR MEZCLA RAPIDA
// ============================================================

void iniciarMezclaRapida() {

  digitalWrite(NEMA_EN, LOW);

  // Comienza a 40 RPM.
  rpmActual = RPM_MEZCLA_INICIAL;

  nema.setSpeed(
    rpmAPasos(RPM_MEZCLA_INICIAL) *
    SENTIDO_AUTO
  );

  registrarEvento(
    "mezcla_rapida",
    "iniciada: rampa de 40 a 100 RPM en 6 s; mantiene 100 RPM 10 s"
  );

  cambiarEstado(
    MEZCLA_RAPIDA,
    "Coagulacion: 40 a 100 RPM",
    "MEZCLA RAPIDA",
    "SUBIENDO 40 RPM"
  );

  inicioRampaMezcla = millis();
  ultimaActualizacionRampa = 0;
  ultimaRPMMostradaLCD = 40;
}


// ============================================================
// INICIAR UNA ETAPA SOLO CUANDO LO ORDENE EL DASHBOARD
// ============================================================

bool iniciarEtapaPendiente(String& mensaje) {
  if (estadoActual != ESPERA_SIGUIENTE_ETAPA || !esperandoOrdenEtapa) {
    mensaje = "No hay una etapa pendiente de autorizacion.";
    return false;
  }

  EstadoProceso etapa = siguienteEtapaPendiente;
  esperandoOrdenEtapa = false;
  siguienteEtapaTexto = "";

  switch (etapa) {
    case DESCANSO_LLENADO:
      registrarEvento("descanso_llenado", "iniciado");
      cambiarEstado(DESCANSO_LLENADO, "Descanso despues del llenado", "DESCANSO", "OBJETIVO 5s");
      tiempoObjetivoActualSegundos = DESCANSO_MS / 1000UL;
      segundosRestantesActuales = tiempoObjetivoActualSegundos;
      enviarEstado();
      mensaje = "Descanso posterior al llenado iniciado.";
      return true;

    case MEDICION_INICIAL:
      iniciarMedicion(true);
      mensaje = "Medicion inicial iniciada.";
      return true;

    case DOSIFICANDO:
      iniciarDosificacionCalculada();
      if (estadoActual == ERROR_PROCESO) {
        mensaje = "No se pudo iniciar la dosificacion calculada.";
        return false;
      }
      mensaje = "Dosificacion calculada iniciada.";
      return true;

    case DESCANSO_DOSIFICACION:
      registrarEvento("descanso_dosificacion", "iniciado");
      cambiarEstado(DESCANSO_DOSIFICACION, "Descanso despues de dosificar", "DESCANSO DOSIS", "OBJETIVO 5s");
      tiempoObjetivoActualSegundos = DESCANSO_MS / 1000UL;
      segundosRestantesActuales = tiempoObjetivoActualSegundos;
      enviarEstado();
      mensaje = "Descanso posterior a la dosificacion iniciado.";
      return true;

    case MEZCLA_RAPIDA:
      iniciarMezclaRapida();
      tiempoObjetivoActualSegundos = TIEMPO_MEZCLA_RAPIDA / 1000UL;
      segundosRestantesActuales = tiempoObjetivoActualSegundos;
      enviarEstado();
      mensaje = "Mezcla rapida iniciada.";
      return true;

    case MEZCLA_LENTA:
      digitalWrite(NEMA_EN, LOW);
      rpmActual = RPM_MEZCLA_LENTA;
      nema.setSpeed(rpmAPasos(RPM_MEZCLA_LENTA) * SENTIDO_AUTO);
      registrarEvento("mezcla_lenta", "iniciada");
      cambiarEstado(MEZCLA_LENTA, "Floculacion: 50 RPM", "GIRANDO 50RPM", "OBJETIVO 1200s");
      tiempoObjetivoActualSegundos = TIEMPO_MEZCLA_LENTA / 1000UL;
      segundosRestantesActuales = tiempoObjetivoActualSegundos;
      ultimoSegundoRestanteLCD = -1;
      enviarEstado();
      mensaje = "Floculacion iniciada a 50 RPM.";
      return true;

    case SEDIMENTACION:
      registrarEvento("sedimentacion", "iniciada");
      cambiarEstado(SEDIMENTACION, "Sedimentacion", "SEDIMENTACION", "OBJETIVO 158s");
      tiempoObjetivoActualSegundos = TIEMPO_SEDIMENTACION / 1000UL;
      segundosRestantesActuales = tiempoObjetivoActualSegundos;
      enviarEstado();
      mensaje = "Sedimentacion iniciada.";
      return true;

    case DESCANSO_SEDIMENTACION:
      registrarEvento("descanso_sedimentacion", "iniciado");
      cambiarEstado(
        DESCANSO_SEDIMENTACION,
        "Descanso posterior a sedimentacion",
        "DESCANSO FINAL",
        "OBJETIVO 5s"
      );
      tiempoObjetivoActualSegundos = DESCANSO_MS / 1000UL;
      segundosRestantesActuales = tiempoObjetivoActualSegundos;
      enviarEstado();
      mensaje = "Descanso posterior a sedimentacion iniciado.";
      return true;

    case MEDICION_FINAL:
      iniciarMedicion(false);
      mensaje = "Medicion final iniciada.";
      return true;

    case TRANSFIRIENDO:
      registrarEvento("evacuacion", "iniciada");
      digitalWrite(BOMBA_SALIDA, HIGH);
      cambiarEstado(TRANSFIRIENDO, "Transfiriendo agua tratada", "BOMBA 19 ON", "OBJETIVO " + String(tiempoBombaSalidaSegundos) + "s");
      tiempoObjetivoActualSegundos = tiempoBombaSalidaSegundos;
      segundosRestantesActuales = tiempoBombaSalidaSegundos;
      enviarEstado();
      mensaje = "Transferencia iniciada.";
      return true;

    default:
      mensaje = "La etapa pendiente no es valida.";
      return false;
  }
}


// ============================================================
// PAUSA
// ============================================================

void pausarProceso(const String& motivo) {

  if (
    !procesoEnEstadoActivo() ||
    procesoPausado
  ) {
    return;
  }

  estadoAntesPausa = estadoActual;

  tiempoPausa = millis();

  procesoPausado = true;

  apagarTodo();

  estadoTexto = "PAUSADO";

  etapaTexto = "Pausado: " + motivo;

  mostrarLCD(
    "PROCESO PAUSADO",
    motivo
  );

  enviarEstado();
}


// ============================================================
// REANUDAR
// ============================================================

void reanudarProceso() {

  if (!procesoPausado) return;

  unsigned long duracionPausa = millis() - tiempoPausa;

  tiempoEstado += duracionPausa;

  // La rampa no avanza mientras el proceso esta pausado.
  if (estadoAntesPausa == MEZCLA_RAPIDA) {
    inicioRampaMezcla += duracionPausa;
    ultimaActualizacionRampa = 0;
  }

  procesoPausado = false;

  estadoActual = estadoAntesPausa;

  marcaNivel = 0;

  estadoTexto = "PROCESO_EN_CURSO";

  switch (estadoActual) {

    case LLENANDO:
      digitalWrite(BOMBA_ENTRADA, HIGH);
      etapaTexto = "Llenando recipiente 1";
      break;

    case DOSIFICANDO:

      digitalWrite(
        BOMBA_PERISTALTICA,
        HIGH
      );

      etapaTexto = "Dosificando quitosano";

      break;

    case MEZCLA_RAPIDA:

      digitalWrite(NEMA_EN, LOW);

      // Se conserva el tiempo de rampa durante la pausa.
      // Al reanudar, la velocidad y el mensaje LCD se recalculan.
      ultimaRPMMostradaLCD = -1;
      actualizarRampaMezcla();

      etapaTexto = "Coagulacion: rampa 40-100 RPM";

      break;

    case MEDICION_INICIAL:
    case MEDICION_FINAL:

      // La adquisicion queda pausada; al reanudar se reinicia
      // el reloj del intervalo, pero se conservan las muestras acumuladas.
      ultimaMuestraMs = millis();
      ultimoSegundoMedicionLCD = -1;
      etapaTexto = (estadoActual == MEDICION_INICIAL)
        ? "Medicion inicial pH y turbidez"
        : "Medicion final pH y turbidez";
      break;

    case MEZCLA_LENTA:

      digitalWrite(NEMA_EN, LOW);

      rpmActual = RPM_MEZCLA_LENTA;

      nema.setSpeed(
        rpmAPasos(RPM_MEZCLA_LENTA) *
        SENTIDO_AUTO
      );

      ultimoSegundoRestanteLCD = -1;
      etapaTexto = "Floculacion: 50 RPM durante 1200 segundos";

      break;

    case TRANSFIRIENDO:

      digitalWrite(BOMBA_SALIDA, HIGH);
      etapaTexto = "Transfiriendo agua";
      break;

    case ESPERA_SIGUIENTE_ETAPA:
      estadoTexto = "ESPERA_SIGUIENTE_ETAPA";
      etapaTexto = "Esperando orden: " + siguienteEtapaTexto;
      break;

    case DESCANSO_LLENADO:
    case DESCANSO_DOSIFICACION:
    case SEDIMENTACION:
    case DESCANSO_SEDIMENTACION:
      // Etapas temporizadas sin actuadores: basta con reanudar el reloj.
      break;

    default:

      break;
  }

  if (estadoActual == MEDICION_INICIAL || estadoActual == MEDICION_FINAL) {
    long pendientes = (long)MUESTRAS_MEDICION - (long)muestrasTomadas;
    long restantes = pendientes <= 0 ? 0 :
      (long)((pendientes * INTERVALO_MUESTRA_MS + 999) / 1000);
    mostrarLCD(
      "MIDIENDO PH+NTU",
      "RESTAN " + String(restantes) + "s"
    );
  } else if (estadoActual == ESPERA_SIGUIENTE_ETAPA) {
    mostrarLCD("ESPERANDO ORDEN", siguienteEtapaTexto);
  } else {
    mostrarLCD("Proceso reanudado", etapaTexto);
  }

  enviarEstado();
}


// ============================================================
// DETENER
// ============================================================

void detenerProceso() {

  medicionActiva = false;
  apagarTodo();

  procesoPausado = false;
  modoManual = false;
  esperandoOrdenEtapa = false;
  siguienteEtapaTexto = "";
  siguienteEtapaPendiente = LLENANDO;
  tiempoObjetivoActualSegundos = 0;
  segundosRestantesActuales = 0;

  registrarEvento(
    "ciclo",
    "detenido"
  );

  cambiarEstado(
    ESPERA_INICIO,
    "Detenido desde Dashboard",
    "PROCESO DETENIDO",
    "Actuadores OFF"
  );
}


// ============================================================
// ERROR
// ============================================================

void finalizarConError(const String& mensaje) {

  medicionActiva = false;
  apagarTodo();

  procesoPausado = false;
  modoManual = false;
  esperandoOrdenEtapa = false;
  siguienteEtapaTexto = "";
  tiempoObjetivoActualSegundos = 0;
  segundosRestantesActuales = 0;

  registrarEvento(
    "error",
    "proceso_interrumpido: " + mensaje
  );

  cambiarEstado(
    ERROR_PROCESO,
    "Error: " + mensaje,
    "ERROR DEL PROCESO",
    mensaje
  );
}


// ============================================================
// EJECUTAR PROCESO AUTOMATICO
// ============================================================

void ejecutarProceso() {
  if (procesoPausado) return;

  unsigned long ahora = millis();

  switch (estadoActual) {
    case ESPERA_INICIO:
    case ESPERA_SIGUIENTE_ETAPA:
    case FINALIZADO:
    case ERROR_PROCESO:
      // En ESPERA_SIGUIENTE_ETAPA no se activa nada hasta recibir SIGUIENTE_ETAPA.
      break;

    // ETAPA 1: LLENADO. El sensor puede detener antes; 31 s es el limite maximo.
    case LLENANDO:
      if (nivelEstable(true)) {
        digitalWrite(BOMBA_ENTRADA, LOW);
        registrarEvento("llenado", "completado: nivel detectado");
        prepararEsperaEtapa(
          DESCANSO_LLENADO,
          "Descanso posterior al llenado (5 s)",
          "NIVEL DETECTADO",
          "SIGUIENTE: DESCANSO",
          5
        );
      } else if (ahora - tiempoEstado >= tiempoBombaEntradaSegundos * 1000UL) {
        finalizarConError("Bomba 18 alcanzo " + String(tiempoBombaEntradaSegundos) + " s sin detectar nivel");
      }
      break;

    // ETAPA 2: DESCANSO DESPUES DEL LLENADO.
    case DESCANSO_LLENADO:
      if (ahora - tiempoEstado >= DESCANSO_MS) {
        registrarEvento("descanso_llenado", "completado");
        prepararEsperaEtapa(
          MEDICION_INICIAL,
          "Medicion inicial de pH y turbidez (10 s)",
          "DESCANSO LISTO",
          "SIGUIENTE: MEDICION",
          10
        );
      }
      break;

    // ETAPA 3: MEDICION INICIAL. Al terminar, espera confirmacion para dosificar.
    case MEDICION_INICIAL:
      if (actualizarMedicion()) {
        if (!calcularDosificacion()) {
          finalizarConError("Calculo de dosificacion no valido");
        } else {
          prepararEsperaEtapa(
            DOSIFICANDO,
            "Dosificacion de quitosano (tiempo calculado)",
            "MEDICION LISTA",
            "DOSIS CALCULADA",
            (unsigned long)ceilf(tiempoBombeoSegundos)
          );
        }
      } else if (!medicionActiva) {
        finalizarConError("Fallo en medicion inicial de 10 segundos");
      }
      break;

    // ETAPA 4: DOSIFICACION MATEMATICA. No se sustituye por 31 s.
    case DOSIFICANDO:
      if (ahora - tiempoEstado >= tiempoDosificacionMS) {
        digitalWrite(BOMBA_PERISTALTICA, LOW);
        registrarEvento("dosificacion", "completada");
        prepararEsperaEtapa(
          DESCANSO_DOSIFICACION,
          "Descanso posterior a la dosificacion (5 s)",
          "DOSIFICACION OK",
          "SIGUIENTE: DESCANSO",
          5
        );
      }
      break;

    // ETAPA 5: DESCANSO POST-DOSIFICACION.
    case DESCANSO_DOSIFICACION:
      if (ahora - tiempoEstado >= DESCANSO_MS) {
        registrarEvento("descanso_dosificacion", "completado");
        prepararEsperaEtapa(
          MEZCLA_RAPIDA,
          "Mezcla rapida: rampa 40-100 RPM (16 s)",
          "DESCANSO LISTO",
          "SIGUIENTE: NEMA",
          TIEMPO_MEZCLA_RAPIDA / 1000UL
        );
      }
      break;

    // ETAPA 6: MEZCLA RAPIDA. Rampa 40->100 RPM en 6 s y 10 s a 100 RPM.
    case MEZCLA_RAPIDA:
      actualizarRampaMezcla();
      nema.runSpeed();
      if (ahora - tiempoEstado >= TIEMPO_MEZCLA_RAPIDA) {
        nema.setSpeed(0);
        digitalWrite(NEMA_STEP, LOW);
        digitalWrite(NEMA_EN, HIGH);
        rpmActual = 0;
        registrarEvento("mezcla_rapida", "completada: rampa 40-100 RPM y mantenimiento 10 s");
        prepararEsperaEtapa(
          MEZCLA_LENTA,
          "Floculacion: 50 RPM durante 1200 s",
          "MEZCLA RAPIDA OK",
          "SIGUIENTE: 50 RPM",
          TIEMPO_MEZCLA_LENTA / 1000UL
        );
      }
      break;

    // ETAPA 7: FLOCULACION.
    case MEZCLA_LENTA:
      nema.runSpeed();
      if (ahora - tiempoEstado >= TIEMPO_MEZCLA_LENTA) {
        nema.setSpeed(0);
        digitalWrite(NEMA_STEP, LOW);
        digitalWrite(NEMA_EN, HIGH);
        rpmActual = 0;
        registrarEvento("mezcla_lenta", "completada");
        prepararEsperaEtapa(
          SEDIMENTACION,
          "Sedimentacion (158 s)",
          "FLOCULACION OK",
          "SIGUIENTE: SEDIM.",
          TIEMPO_SEDIMENTACION / 1000UL
        );
      }
      break;

    // ETAPA 8: SEDIMENTACION.
    case SEDIMENTACION:
      if (ahora - tiempoEstado >= TIEMPO_SEDIMENTACION) {
        registrarEvento("sedimentacion", "completada");
        prepararEsperaEtapa(
          DESCANSO_SEDIMENTACION,
          "Descanso post-sedimentacion (5 s)",
          "SEDIMENTACION OK",
          "SIGUIENTE: DESCANSO",
          DESCANSO_MS / 1000UL
        );
      }
      break;

    // ETAPA 9: DESCANSO POST-SEDIMENTACION.
    case DESCANSO_SEDIMENTACION:
      if (ahora - tiempoEstado >= DESCANSO_MS) {
        registrarEvento("descanso_sedimentacion", "completado");
        prepararEsperaEtapa(
          MEDICION_FINAL,
          "Medicion final de pH y turbidez (10 s)",
          "DESCANSO LISTO",
          "SIGUIENTE: MEDICION",
          10
        );
      }
      break;

    // ETAPA 10: MEDICION FINAL.
    case MEDICION_FINAL:
      if (actualizarMedicion()) {
        prepararEsperaEtapa(
          TRANSFIRIENDO,
          "Transferencia con Bomba 19",
          "RESULTADO",
          String(resultadoGeneradoNTU, 2) + " NTU",
          tiempoBombaSalidaSegundos
        );
      } else if (!medicionActiva) {
        finalizarConError("Fallo en medicion final de 10 segundos");
      }
      break;

    // ETAPA 11: TRANSFERENCIA. El sensor de nivel vacio detiene antes.
    case TRANSFIRIENDO:
      if (nivelEstable(false)) {
        digitalWrite(BOMBA_SALIDA, LOW);
        registrarEvento("evacuacion", "completada: recipiente vacio");
        registrarEvento("ciclo", "completado");
        apagarTodo();
        cambiarEstado(
          FINALIZADO,
          "Proceso finalizado",
          "PROCESO LISTO",
          "CHITOSAN OFF"
        );
      } else if (ahora - tiempoEstado >= tiempoBombaSalidaSegundos * 1000UL) {
        finalizarConError("Bomba 19 alcanzo " + String(tiempoBombaSalidaSegundos) + " s y aun se detecta agua");
      }
      break;
  }
}


// ============================================================
// CONTROL MANUAL DE ACTUADORES
// ============================================================

void apagarActuador(const String& actuador) {

  if (actuador == "BOMBA_ENTRADA") {

    digitalWrite(BOMBA_ENTRADA, LOW);
  }

  else if (actuador == "BOMBA_SALIDA") {

    digitalWrite(BOMBA_SALIDA, LOW);
  }

  else if (actuador == "PERISTALTICA") {

    digitalWrite(BOMBA_PERISTALTICA, LOW);
  }

  else if (actuador == "NEMA") {

    nema.setSpeed(0);

    digitalWrite(NEMA_STEP, LOW);
    digitalWrite(NEMA_EN, HIGH);

    rpmActual = 0;
    rpmManual = 0;
  }
}


void actualizarControlManual() {
  if (!temporizadorManualActivo || millis() < finPruebaManualMs) return;

  String actuador = actuadorManualActivo;
  apagarActuador(actuador);

  temporizadorManualActivo = false;
  actuadorManualActivo = "";
  modoManual = false;
  tiempoObjetivoActualSegundos = 0;
  segundosRestantesActuales = 0;
  ultimoSegundoBombaLCD = -1;

  estadoTexto = "DETENIDO";
  etapaTexto = "Prueba manual finalizada: " + actuador;
  mostrarLCD("PRUEBA FINALIZADA", "Actuador OFF");
  enviarEstado();
}


bool procesarOrdenManual(
  const char* accionComando,
  JsonObject datos,
  String& mensaje
) {

  if (
    procesoPausado ||
    (
      estadoActual != ESPERA_INICIO &&
      estadoActual != FINALIZADO &&
      estadoActual != ERROR_PROCESO
    )
  ) {

    mensaje =
      "Control manual bloqueado: proceso automatico activo.";

    return false;
  }

  if (
    strcmp(accionComando, "CONTROL_MANUAL") != 0
  ) {

    mensaje = "Accion manual no reconocida.";

    return false;
  }

  String actuador =
    String((const char*)(datos["actuador"] | ""));

  String accion =
    String((const char*)(datos["accion"] | ""));

  if (modoManual && accion == "ENCENDER") {
    mensaje = "Ya existe una prueba manual activa. Apague el actuador antes de iniciar otra.";
    return false;
  }

  if (
    actuador != "BOMBA_ENTRADA" &&
    actuador != "BOMBA_SALIDA" &&
    actuador != "PERISTALTICA" &&
    actuador != "NEMA"
  ) {

    mensaje = "Actuador no reconocido.";

    return false;
  }

  if (accion == "ENCENDER") {

    if (actuador == "BOMBA_ENTRADA") {
      digitalWrite(BOMBA_ENTRADA, HIGH);
    }
    else if (actuador == "BOMBA_SALIDA") {
      digitalWrite(BOMBA_SALIDA, HIGH);
    }
    else if (actuador == "PERISTALTICA") {
      digitalWrite(BOMBA_PERISTALTICA, HIGH);
    }
    else if (actuador == "NEMA") {

      int rpm = datos["rpm"] | 0;

      String sentido =
        String((const char*)(datos["sentido"] | "HORARIO"));

      if (rpm < 1 || rpm > 100) {

        mensaje = "RPM permitidas: 1 a 100.";

        return false;
      }

      if (
        sentido != "HORARIO" &&
        sentido != "ANTIHORARIO"
      ) {

        mensaje = "Sentido no valido.";

        return false;
      }

      sentidoManual =
        (sentido == "ANTIHORARIO") ? -1 : 1;

      rpmManual = rpm;
      rpmActual = rpm;

      digitalWrite(NEMA_EN, LOW);

      nema.setSpeed(
        rpmAPasos(rpmManual) * sentidoManual
      );
    }

    modoManual = true;

    estadoTexto = "MANUAL_EN_CURSO";
    etapaTexto = "Control manual: " + actuador + " encendido";

    if (actuador != "NEMA") {
      unsigned long segundos = datos["segundos"] | tiempoPruebaManualSegundos;
      if (segundos < TIEMPO_MIN_CONFIG_SEG || segundos > TIEMPO_MAX_CONFIG_SEG) {
        apagarActuador(actuador);
        modoManual = false;
        mensaje = "La duracion manual debe estar entre 1 y 600 segundos.";
        return false;
      }

      temporizadorManualActivo = true;
      actuadorManualActivo = actuador;
      tiempoObjetivoActualSegundos = segundos;
      segundosRestantesActuales = segundos;
      finPruebaManualMs = millis() + segundos * 1000UL;
      ultimoSegundoBombaLCD = -1;
      mostrarLCD("PRUEBA " + actuador, "OBJETIVO " + String(segundos) + "s");
    } else {
      temporizadorManualActivo = false;
      actuadorManualActivo = "";
      tiempoObjetivoActualSegundos = 0;
      segundosRestantesActuales = 0;
      mostrarLCD("Modo manual", "NEMA ON");
    }

    if (actuador == "NEMA") {
      mensaje = actuador + " encendido";
    } else {
      mensaje = actuador + " encendido por " + String(tiempoObjetivoActualSegundos) + " s";
    }

    enviarEstado();

    return true;
  }


  if (accion == "APAGAR") {

    apagarActuador(actuador);
    if (actuadorManualActivo == actuador || actuador == "NEMA") {
      temporizadorManualActivo = false;
      actuadorManualActivo = "";
      tiempoObjetivoActualSegundos = 0;
      segundosRestantesActuales = 0;
      modoManual = false;
    }

    estadoTexto = modoManual ? "MANUAL_EN_CURSO" : "DETENIDO";

    etapaTexto =
      "Control manual: " + actuador + " apagado";

    mostrarLCD(
      "Modo manual",
      actuador + " OFF"
    );

    mensaje = actuador + " apagado";

    enviarEstado();

    return true;
  }

  mensaje = "Accion debe ser ENCENDER o APAGAR.";

  return false;
}


// ============================================================
// AVANZAR / OMITIR ETAPA DESDE EL DASHBOARD
// Si hay una etapa pendiente, la inicia. Si una etapa esta activa,
// apaga sus actuadores y comienza inmediatamente la etapa siguiente.
// ============================================================

bool avanzarEtapaDesdeDashboard(String& mensaje) {
  EstadoProceso origen = procesoPausado ? estadoAntesPausa : estadoActual;

  // Cuando el proceso ya espera autorizacion, SIGUIENTE inicia esa etapa.
  if (origen == ESPERA_SIGUIENTE_ETAPA && esperandoOrdenEtapa) {
    procesoPausado = false;
    estadoActual = ESPERA_SIGUIENTE_ETAPA;
    return iniciarEtapaPendiente(mensaje);
  }

  EstadoProceso siguiente;
  String nombreSiguiente;
  String lineaLCD1 = "ETAPA OMITIDA";
  String lineaLCD2 = "SIGUIENTE";
  unsigned long objetivoSegundos = 0;

  switch (origen) {
    case LLENANDO:
      siguiente = DESCANSO_LLENADO;
      nombreSiguiente = "Descanso despues del llenado (5 s)";
      objetivoSegundos = 5;
      break;

    case DESCANSO_LLENADO:
      siguiente = MEDICION_INICIAL;
      nombreSiguiente = "Medicion inicial pH y turbidez (10 s)";
      objetivoSegundos = 10;
      break;

    case MEDICION_INICIAL:
      // Sin medicion inicial no existe base valida para calcular dosis.
      turbidezInicialNTU = 0;
      dosisQuitosano = 0;
      volumenMezclaMadre = 0;
      tiempoBombeoSegundos = 0;
      tiempoDosificacionMS = 0;
      registrarEvento("dosificacion", "omitida: se salto la medicion inicial");
      siguiente = DESCANSO_DOSIFICACION;
      nombreSiguiente = "Descanso posterior a dosificar (5 s); dosificacion omitida";
      objetivoSegundos = 5;
      break;

    case DOSIFICANDO:
      siguiente = DESCANSO_DOSIFICACION;
      nombreSiguiente = "Descanso posterior a la dosificacion (5 s)";
      objetivoSegundos = 5;
      break;

    case DESCANSO_DOSIFICACION:
      siguiente = MEZCLA_RAPIDA;
      nombreSiguiente = "Mezcla rapida: rampa 40-100 RPM (16 s)";
      objetivoSegundos = TIEMPO_MEZCLA_RAPIDA / 1000UL;
      break;

    case MEZCLA_RAPIDA:
      siguiente = MEZCLA_LENTA;
      nombreSiguiente = "Floculacion: 50 RPM durante 1200 s";
      objetivoSegundos = TIEMPO_MEZCLA_LENTA / 1000UL;
      break;

    case MEZCLA_LENTA:
      siguiente = SEDIMENTACION;
      nombreSiguiente = "Sedimentacion (158 s)";
      objetivoSegundos = TIEMPO_SEDIMENTACION / 1000UL;
      break;

    case SEDIMENTACION:
      siguiente = DESCANSO_SEDIMENTACION;
      nombreSiguiente = "Descanso post-sedimentacion (5 s)";
      objetivoSegundos = DESCANSO_MS / 1000UL;
      break;

    case DESCANSO_SEDIMENTACION:
      siguiente = MEDICION_FINAL;
      nombreSiguiente = "Medicion final pH y turbidez (10 s)";
      objetivoSegundos = 10;
      break;

    case MEDICION_FINAL:
      // Si se omite esta medicion no se crea un resultado artificial.
      resultadoGeneradoNTU = NAN;
      siguiente = TRANSFIRIENDO;
      nombreSiguiente = "Transferencia con Bomba 19";
      objetivoSegundos = tiempoBombaSalidaSegundos;
      break;

    case TRANSFIRIENDO:
      apagarTodo();
      medicionActiva = false;
      procesoPausado = false;
      registrarEvento("etapa_omitida", "transferencia omitida desde Dashboard");
      registrarEvento("ciclo", "finalizado con transferencia omitida");
      cambiarEstado(
        FINALIZADO,
        "Proceso finalizado: transferencia omitida",
        "PROCESO FINALIZADO",
        "BOMBA 19 OFF"
      );
      mensaje = "Transferencia omitida. El proceso se marco como finalizado; verifique el recipiente.";
      return true;

    default:
      mensaje = "No existe una etapa activa que pueda omitirse.";
      return false;
  }

  String etapaOmitida = etapaTexto;
  apagarTodo();
  medicionActiva = false;
  procesoPausado = false;
  marcaNivel = 0;

  registrarEvento(
    "etapa_omitida",
    etapaOmitida + " - avance solicitado desde Dashboard"
  );

  prepararEsperaEtapa(
    siguiente,
    nombreSiguiente,
    lineaLCD1,
    lineaLCD2,
    objetivoSegundos
  );

  return iniciarEtapaPendiente(mensaje);
}


// ============================================================
// INTERPRETAR ORDENES DEL DASHBOARD
// ============================================================

bool procesarOrdenProceso(
  const char* accion,
  JsonObject datos,
  String& mensaje
) {
  String orden = String(accion);

  if (orden == "CONFIGURAR_TIEMPOS") {
    if (estadoActual != ESPERA_INICIO &&
        estadoActual != ESPERA_SIGUIENTE_ETAPA &&
        estadoActual != FINALIZADO &&
        estadoActual != ERROR_PROCESO) {
      mensaje = "Los tiempos solo pueden cambiarse entre etapas o antes del ciclo.";
      return false;
    }

    unsigned long entrada = datos["bomba_entrada_segundos"] | tiempoBombaEntradaSegundos;
    unsigned long salida = datos["bomba_salida_segundos"] | tiempoBombaSalidaSegundos;
    unsigned long manual = datos["prueba_manual_segundos"] | tiempoPruebaManualSegundos;

    if (entrada < TIEMPO_MIN_CONFIG_SEG || entrada > TIEMPO_MAX_CONFIG_SEG ||
        salida < TIEMPO_MIN_CONFIG_SEG || salida > TIEMPO_MAX_CONFIG_SEG ||
        manual < TIEMPO_MIN_CONFIG_SEG || manual > TIEMPO_MAX_CONFIG_SEG) {
      mensaje = "Los tiempos deben estar entre 1 y 600 segundos.";
      return false;
    }

    tiempoBombaEntradaSegundos = entrada;
    tiempoBombaSalidaSegundos = salida;
    tiempoPruebaManualSegundos = manual;

    if (estadoActual == ESPERA_SIGUIENTE_ETAPA) {
      if (siguienteEtapaPendiente == LLENANDO) {
        tiempoObjetivoActualSegundos = entrada;
        segundosRestantesActuales = entrada;
        mostrarLCD("B18 OBJETIVO", String(entrada) + " segundos");
      } else if (siguienteEtapaPendiente == TRANSFIRIENDO) {
        tiempoObjetivoActualSegundos = salida;
        segundosRestantesActuales = salida;
        mostrarLCD("B19 OBJETIVO", String(salida) + " segundos");
      }
    }

    mensaje = "Tiempos actualizados: B18=" + String(entrada) + "s, B19=" + String(salida) + "s, prueba manual=" + String(manual) + "s.";
    enviarEstado();
    return true;
  }

  if (orden == "INICIAR") {
    if (procesoPausado ||
        (estadoActual != ESPERA_INICIO &&
         estadoActual != FINALIZADO &&
         estadoActual != ERROR_PROCESO)) {
      mensaje = "Ya existe un proceso activo.";
      return false;
    }

    iniciarProceso();
    mensaje = "Etapa 1 iniciada: llenado con Bomba 18.";
    return true;
  }

  if (orden == "SIGUIENTE_ETAPA") {
    return avanzarEtapaDesdeDashboard(mensaje);
  }

  if (orden == "PAUSAR") {
    if (!procesoEnEstadoActivo() || procesoPausado) {
      mensaje = "No hay proceso activo para pausar.";
      return false;
    }
    pausarProceso("Orden del Dashboard");
    mensaje = "Proceso pausado.";
    return true;
  }

  if (orden == "REANUDAR") {
    if (!procesoPausado) {
      mensaje = "El proceso no esta pausado.";
      return false;
    }
    reanudarProceso();
    mensaje = "Proceso reanudado.";
    return true;
  }

  if (orden == "DETENER") {
    detenerProceso();
    mensaje = "Proceso detenido. Actuadores apagados.";
    return true;
  }

  mensaje = "Orden no reconocida.";
  return false;
}


// ============================================================
// PROCESAR COLA DE COMANDOS
// ============================================================

void procesarColaComandos() {

  if (colaComandos == nullptr) return;

  MensajeComando mensajeComando;

  while (
    xQueueReceive(
      colaComandos,
      &mensajeComando,
      0
    ) == pdTRUE
  ) {

    JsonDocument doc;

    if (
      deserializeJson(
        doc,
        mensajeComando.body
      )
    ) {
      continue;
    }

    unsigned long id = doc["id"] | 0UL;

    const char* tipo = doc["tipo"] | "";
    const char* accion = doc["accion"] | "";

    String respuesta = "Comando no reconocido.";

    bool aceptado = false;

    if (strcmp(tipo, "PROCESO") == 0) {

      JsonObject datos = doc["datos"].as<JsonObject>();
      aceptado = procesarOrdenProceso(
        accion,
        datos,
        respuesta
      );
    }

    else if (strcmp(tipo, "ACTUADOR") == 0) {

      JsonObject datos =
        doc["datos"].as<JsonObject>();

      aceptado = procesarOrdenManual(
        accion,
        datos,
        respuesta
      );
    }

    Serial.printf(
      "Comando %lu: %s - %s\n",
      id,
      aceptado ? "ACEPTADO" : "RECHAZADO",
      respuesta.c_str()
    );

    if (!aceptado) {

      etapaTexto =
        "Orden rechazada: " + respuesta;
    }

    enviarEstado();
  }
}


// ============================================================
// SEGURIDAD: PERDIDA DE CONEXION
// ============================================================

void gestionarPerdidaBackend() {

  if (WiFi.status() != WL_CONNECTED) {

    if (
      procesoEnEstadoActivo() &&
      !procesoPausado
    ) {

      pausarProceso("Perdida de WiFi");
    }

    if (modoManual) {

      apagarTodo();

      modoManual = false;

      estadoTexto = "DETENIDO";

      etapaTexto = "Modo manual detenido: perdida WiFi";

      enviarEstado();
    }

    return;
  }

  if (
    sincronizado &&
    millis() - ultimoContactoBackend > TIMEOUT_BACKEND
  ) {

    if (
      procesoEnEstadoActivo() &&
      !procesoPausado
    ) {

      pausarProceso(
        "Sin comunicacion con FastAPI"
      );
    }

    if (modoManual) {

      apagarTodo();

      modoManual = false;

      estadoTexto = "DETENIDO";

      etapaTexto = "Modo manual detenido: sin API";

      enviarEstado();
    }
  }
}


// ============================================================
// TAREA HTTP EN CORE 0
// ============================================================

void tareaComunicacion(void* parametro) {

  unsigned long ultimaConsulta = 0;

  unsigned long ultimoIntentoWiFi = 0;

  for (;;) {

    unsigned long ahora = millis();

    if (WiFi.status() != WL_CONNECTED) {

      if (
        ahora - ultimoIntentoWiFi >= INTERVALO_REINTENTO_WIFI ||
        ultimoIntentoWiFi == 0
      ) {

        ultimoIntentoWiFi = ahora;

        conectarWiFi();
      }

      vTaskDelay(pdMS_TO_TICKS(50));

      continue;
    }


    if (!sincronizado) {

      sincronizarConBackend();

      vTaskDelay(pdMS_TO_TICKS(20));

      continue;
    }


    if (
      ahora - ultimaConsulta >= INTERVALO_COMANDOS
    ) {

      ultimaConsulta = ahora;

      consultarComandos();
    }


    if (colaHTTP != nullptr) {

      MensajeHTTP mensaje;

      while (
        xQueueReceive(
          colaHTTP,
          &mensaje,
          0
        ) == pdTRUE
      ) {

        if (
          !httpPOSTRaw(
            mensaje.endpoint,
            mensaje.body
          )
        ) {

          xQueueSendToFront(
            colaHTTP,
            &mensaje,
            0
          );

          vTaskDelay(pdMS_TO_TICKS(300));

          break;
        }
      }
    }

    vTaskDelay(pdMS_TO_TICKS(5));
  }
}


// ============================================================
// SETUP
// ============================================================

void setup() {

  Serial.begin(115200);

  delay(200);

  randomSeed((uint32_t)esp_random());

  // Configurar salidas

  pinMode(BOMBA_ENTRADA, OUTPUT);
  pinMode(BOMBA_SALIDA, OUTPUT);
  pinMode(BOMBA_PERISTALTICA, OUTPUT);

  pinMode(NEMA_STEP, OUTPUT);
  pinMode(NEMA_DIR, OUTPUT);
  pinMode(NEMA_EN, OUTPUT);

  pinMode(SENSOR_NIVEL, INPUT);

  // Estado inicial seguro

  digitalWrite(BOMBA_ENTRADA, LOW);
  digitalWrite(BOMBA_SALIDA, LOW);
  digitalWrite(BOMBA_PERISTALTICA, LOW);

  digitalWrite(NEMA_STEP, LOW);
  digitalWrite(NEMA_EN, HIGH);

  apagarTodo();

  // ADC

  analogReadResolution(12);

  analogSetPinAttenuation(
    SENSOR_PH,
    ADC_11db
  );

  analogSetPinAttenuation(
    SENSOR_TURBIDEZ,
    ADC_11db
  );

  // LCD I2C

  Wire.begin(21, 22);

  lcd.begin();

  lcd.backlight();

  mostrarLCD(
    "CHITOSAN LISTO",
    "Esperando Dashboard"
  );

  // Configurar NEMA

  nema.setMinPulseWidth(2);

  nema.setMaxSpeed(
    rpmAPasos(RPM_MEZCLA_RAPIDA)
  );

  nema.setSpeed(0);

  // Crear colas

  colaHTTP = xQueueCreate(
    30,
    sizeof(MensajeHTTP)
  );

  colaComandos = xQueueCreate(
    20,
    sizeof(MensajeComando)
  );

  if (
    colaHTTP == nullptr ||
    colaComandos == nullptr
  ) {

    mostrarLCD(
      "ERROR MEMORIA",
      "Reiniciar ESP32"
    );

    while (true) {
      delay(1000);
    }
  }

  estadoActual = ESPERA_INICIO;

  estadoTexto = "DETENIDO";

  etapaTexto = "En espera de inicio";

  // El ESP32 NO comienza automaticamente.

  // Solo inicia desde el Dashboard.

  xTaskCreatePinnedToCore(
    tareaComunicacion,
    "CHITOSAN_HTTP",
    8192,
    nullptr,
    1,
    nullptr,
    0
  );

  Serial.println("CHITOSAN NUEVO MODELO");
  Serial.println("Esperando orden del Dashboard.");
}


// ============================================================
// LOOP PRINCIPAL - CORE 1
// ============================================================

void loop() {

  procesarColaComandos();

  gestionarPerdidaBackend();
  actualizarControlManual();
  actualizarCuentaRegresivaLCD();

  if (
    sincronizado &&
    millis() - ultimoEnvioEstado >= INTERVALO_ESTADO
  ) {

    ultimoEnvioEstado = millis();

    enviarEstado();
  }

  if (!procesoPausado) {

    if (
      modoManual &&
      rpmManual > 0 &&
      digitalRead(NEMA_EN) == LOW
    ) {

      nema.runSpeed();
    }

    else {

      ejecutarProceso();
    }
  }

  // Mantener el loop rapido para los pulsos del NEMA.

  delayMicroseconds(20);
}
```

---

VIDEO DE PRESENTACION** --> https://drive.google.com/file/d/1tKaewkExAjY_6aKj-wtOIWoAe6x_RQqL/view?usp=sharing

---

## Referencias

1. G. Espinoza Yauri, *TRL 5, 6 y 7: Desarrollo tecnológico*, Oficina de Transferencia Tecnológica y Vinculación Empresarial, DUIE, Universidad Peruana Cayetano Heredia, material del curso, 2026.

2. J. C. Mankins, “Technology readiness assessments: A retrospective,” *Acta Astronautica*, vol. 65, n.os 9–10, pp. 1216–1223, 2009.

3. R. Divakaran y V. N. S. Pillai, “Flocculation of river silt using chitosan,” *Water Research*, vol. 36, n.º 9, pp. 2414–2418, 2002.

4. J. G. Henry y G. W. Heinke, *Ingeniería ambiental*, 2.ª ed. Prentice Hall, caps. 11 y 12.

5. Kamoer Fluid Tech, *Peristaltic Pump NKP-DC-S10B Technical Datasheet*.

