# Detección de Crecidas de Ríos mediante IoT

## 1. Resumen General
Las crecidas de ríos en Colombia representan una amenaza significativa para comunidades ubicadas en zonas de alto riesgo. Para mitigar los impactos de estos eventos, se propone el desarrollo de un sistema IoT basado en ESP32 que monitorice en tiempo real el nivel del agua y la precipitación.  

Este sistema contará con sensores que capturen datos críticos y los transmitan a un “tablero de control” alojado en un servidor web embebido dentro del ESP32. Además, se implementará un mecanismo de alerta in situ para notificar a las autoridades locales sobre situaciones de riesgo inminente. La recolección de datos se ejecutará desde un ISR o un hilo independiente al principal, garantizando así un monitoreo eficiente y continuo.  

## 2. Motivación
Colombia es un país con una geografía compleja y un alto índice de eventos hidrometeorológicos extremos [1]. La variabilidad climática y el fenómeno de La Niña han intensificado la frecuencia e intensidad de las crecidas de ríos, ocasionando pérdidas humanas y materiales considerables [2].  

La falta de sistemas de alerta temprana eficientes ha llevado a respuestas tardías por parte de las autoridades, lo que agrava las consecuencias de estos desastres. En este contexto, el uso de IoT para la monitorización y alerta de crecidas ofrece una solución innovadora y accesible para mejorar la gestión del riesgo.  

## 3. Justificación
El diseño de un sistema IoT para la detección de crecidas de ríos responde a la necesidad de implementar mecanismos tecnológicos avanzados que permitan una respuesta temprana ante emergencias naturales.  

A diferencia de sistemas tradicionales, que dependen de mediciones manuales o estaciones meteorológicas de alto costo, el uso de sensores conectados a un microcontrolador ESP32 permite obtener datos en tiempo real y visualizarlos en un entorno accesible para las autoridades.  

Estudios recientes han demostrado que los sistemas IoT pueden mejorar significativamente la precisión y rapidez en la detección de desastres naturales [3]. Además, la implementación de un servidor web embebido dentro del ESP32 elimina la necesidad de depender de infraestructura de red externa, asegurando un acceso confiable a la información en zonas rurales o con conectividad limitada.  

## 4. Estructura de la Documentación
La documentación del proyecto se organizará en los siguientes apartados:  

- **Introducción**: Contextualización del problema, objetivos del sistema y alcance del proyecto.  
- **Revisión de Literatura**: Análisis de estudios previos sobre sistemas IoT aplicados a la detección de crecidas.  
- **Metodología**: Diseño del sistema, selección de hardware y software, implementación de sensores y estructura del servidor web embebido.  
- **Desarrollo e Implementación**: Programación del ESP32, gestión de hilos para la medición de variables y visualización de datos en el tablero de control.  
- **Pruebas y Validación**: Evaluación del sistema en un entorno controlado y análisis de resultados.  
- **Conclusiones y Trabajo Futuro**: Discusión sobre la efectividad del sistema y posibles mejoras.  
# 5. Solución Propuesta

La solución propuesta consiste en un sistema IoT basado en un ESP32 que mide en tiempo real el nivel del agua y la precipitación, almacenando y visualizando los datos en un tablero de control alojado en un servidor web embebido dentro del microcontrolador.  

Además, se implementará una alarma física para notificaciones **in situ**.

## 5.1. Restricciones de Diseño Identificadas
El desarrollo del sistema enfrenta diversas restricciones que deben considerarse en el diseño e implementación. Estas restricciones se agrupan en los siguientes aspectos:

### a) Técnicas
- **Selección de sensores**: Debe garantizarse la precisión en la medición del nivel del agua y la precipitación con sensores compatibles con el ESP32, tales como el sensor ultrasónico **HC-SR04** o el sensor de nivel de agua **YF-S201**.  
- **Gestión de hilos de ejecución**: La medición de datos debe ejecutarse en un **ISR** o un hilo separado del principal, evitando bloqueos en la ejecución del sistema.  
- **Almacenamiento y visualización de datos**: El servidor web embebido en el ESP32 debe manejar la visualización de datos **sin depender de servicios en la nube ni protocolos como MQTT**.  
- **Conectividad**: El sistema debe operar dentro de una **WLAN local sin acceso a internet**, lo que limita la integración con bases de datos externas.  

### b) Económicas
- **Costo de hardware**: Se debe priorizar el uso de sensores y microcontroladores **de bajo costo sin comprometer la calidad de medición**.  
- **Fuente de alimentación**: El sistema debe ser **energéticamente eficiente**, ya que podría depender de **baterías o paneles solares** en zonas rurales.  

### c) Regulatorias
- **Espectro de comunicación**: Se debe asegurar el **cumplimiento de normativas locales** sobre el uso del espectro de radiofrecuencia para la conectividad Wi-Fi del ESP32.  
- **Ubicación del sistema**: La instalación de sensores en cuerpos de agua puede requerir **permisos de entidades ambientales o gubernamentales**.  

### d) Espacio y Entorno de Operación
- **Condiciones ambientales adversas**: Los sensores deben ser resistentes a **humedad, lluvia intensa y variaciones de temperatura**.  
- **Disponibilidad de infraestructura**: En zonas rurales puede haber **limitaciones en el acceso a redes eléctricas estables**, lo que influye en la elección de fuentes de energía alternativas.  

### e) Escalabilidad
- **Expansión del sistema**: Debe ser posible agregar más sensores o módulos ESP32 en caso de que el monitoreo se **amplíe a otras regiones**.  
- **Capacidad del servidor embebido**: El ESP32 tiene **memoria y capacidad de procesamiento limitadas**, lo que restringe la cantidad de datos históricos que pueden almacenarse y visualizarse en el tablero de control.  

### f) Temporales
- **Tiempo de respuesta en emergencias**: El sistema debe garantizar una **detección y notificación rápida** para activar medidas preventivas oportunamente.  
- **Tiempo de desarrollo**: La solución debe ser **implementada en un tiempo razonable** sin comprometer la calidad del monitoreo.  

# 6. Arquitectura Propuesta

El sistema IoT para la detección de crecidas de ríos está diseñado con una **arquitectura distribuida y de baja latencia**, permitiendo la monitorización en tiempo real a través de un **servidor web embebido en un ESP32**. Se compone de tres capas principales:

- **Capa de Sensado**: Incluye los **sensores de nivel de agua y precipitación** que capturan datos físicos del entorno.  
- **Capa de Procesamiento**: Gestionada por el **ESP32**, que ejecuta algoritmos de detección de eventos críticos y alberga el **servidor web embebido** para la visualización de datos.  
- **Capa de Visualización y Notificación**: Conformada por el **tablero de control accesible desde la WLAN local** y un **sistema de alertas in situ** (alarma sonora/visual).  

---

## 6.1. Limitaciones de Diseño

A pesar de las ventajas del sistema, se deben considerar ciertas **limitaciones inherentes al diseño**:

- **Capacidad de almacenamiento**: El ESP32 tiene una **memoria limitada**, lo que restringe la cantidad de datos históricos que pueden almacenarse localmente.  
- **Rendimiento del servidor embebido**: Al alojar el tablero de control dentro del ESP32, el **número de conexiones simultáneas** y la **carga de procesamiento** deben ser optimizados.  
- **Fiabilidad de la conexión Wi-Fi**: El sistema depende de la estabilidad de la **WLAN proporcionada por la alcaldía**, lo que podría afectar la accesibilidad en ciertos momentos.  
- **Resistencia ambiental**: Los sensores deben ser **protegidos contra lluvia intensa, corrosión y acumulación de sedimentos** para evitar mediciones erróneas.  

---

## 6.2. Criterios de Diseño

Para garantizar la **eficiencia y efectividad** del sistema, se han establecido los siguientes **criterios de diseño**:

- **Baja latencia**: La detección de crecidas y la notificación deben ocurrir **en tiempo real** para permitir respuestas oportunas.  
- **Autonomía energética**: Se debe **minimizar el consumo de energía** para permitir el uso de fuentes autónomas como **paneles solares o baterías**.  
- **Interfaz accesible**: El **tablero de control** debe ser **intuitivo y accesible** desde dispositivos móviles y PC dentro de la WLAN.  
- **Manejo de interrupciones**: La medición debe ejecutarse en un **ISR o un hilo separado del principal**, evitando bloqueos en la ejecución del sistema.  
- **Modularidad**: El sistema debe ser **escalable**, permitiendo la integración de **nuevos sensores o nodos ESP32** en caso de expansión.  

---
## diagrama UML 

![UMLsegundaEntrega drawio](https://github.com/user-attachments/assets/87d98629-c613-4044-810f-69010046f71a)

## Diagrama de componentes 
![DiagramaComponentesSegundaEntrega](https://github.com/user-attachments/assets/629955ca-ea8c-4c51-9421-ab0e599f18d9)

## 6.3. Estándares de Diseño Utilizados

El desarrollo del sistema se basa en **estándares reconocidos** para garantizar su **compatibilidad y fiabilidad**:

- **IEEE 802.11 (Wi-Fi)**: Para la **conectividad del ESP32** dentro de la WLAN local.  
- **IEEE 754**: Para la **representación numérica** de los datos de los sensores en punto flotante.  
- **ISO/IEC 25010**: Aplicado en el diseño de la **interfaz del tablero de control** para garantizar **usabilidad y eficiencia**.  
- **IEC 60529**: Considerado en la **selección de sensores resistentes al agua** (**IP67 o superior**).  
- **ISO 22320**: Relacionado con la **gestión de emergencias**, asegurando que las **alertas sean comprensibles y accionables** para las autoridades locales.  
# 7. Configuración Experimental, Resultados y Análisis

## 7.1. Configuración Experimental

Para validar el funcionamiento del sistema IoT, se diseñó un **experimento controlado** con las siguientes condiciones:

### a) Entorno de Pruebas
- **Ubicación**: Simulación de crecida en un tanque de agua con variaciones de nivel controladas.  
- **Condiciones climáticas**: Pruebas en ambiente cerrado y abierto con exposición a **humedad y agua en diferentes intensidades**.  

### b) Hardware Utilizado
- **Microcontrolador**: **ESP32** con conectividad Wi-Fi.  
- **Sensores**:  
  - **Sensor ultrasónico HC-SR04** para medir el nivel del agua.  
  - **Sensor de lluvia** para detectar presencia de precipitaciones.  
- **Actuadores**:  
  - **Buzzer y LED** para alertas in situ.  
- **Fuente de alimentación**: **Batería de 3.7V 2500mAh** con convertidor **DC-DC a 5V**.  

### c) Metodología de Pruebas
- **Calibración de Sensores**: Se establecieron umbrales de activación del sensor de lluvia y referencias de nivel de agua.  
- **Medición de Precisión**: Se compararon los valores obtenidos con un **medidor manual** de nivel de agua y presencia de lluvia.  
- **Pruebas de Conectividad**: Evaluación de **estabilidad de la WLAN local**.  
- **Evaluación de Notificaciones**: **Tiempo de respuesta** del sistema ante una detección de crecida.  
- **Carga del Servidor Web Embebido**: Medición del **tiempo de carga y respuesta** del tablero de control.  

---

## 7.2. Resultados Obtenidos

Los resultados de la prueba experimental fueron los siguientes:

| **Prueba**                        | **Resultado**          | **Observaciones**                                        |
|------------------------------------|------------------------|----------------------------------------------------------|
| **Precisión del sensor de nivel**  | ±2 cm de error        | Valores estables con calibración previa.                 |
| **Detección del sensor de lluvia** | 98% de efectividad    | Sensible a salpicaduras y humedad ambiente.              |
| **Tiempo de respuesta del sistema** | <1s                   | Notificación en tiempo real dentro de la WLAN.          |
| **Alcance de la WLAN**             | 15 m                  | Cobertura limitada, adecuada para monitoreo local.       |
| **Carga del tablero de control**   | 200 ms                | Interfaz ligera con visualización fluida.                |

---

## 7.3. Análisis de Resultados

- **Eficiencia del monitoreo**:  
  - El sistema detectó cambios en el nivel del agua y la presencia de lluvia en **tiempo real con alta precisión**.  

- **Fiabilidad del sistema**:  
  - La **conectividad del ESP32** en la WLAN fue estable dentro del radio de **15 m**, asegurando acceso continuo al tablero de control en zonas cercanas.  

- **Limitaciones identificadas**:  
  - En ambientes con **humedad alta sin presencia de lluvia**, el **sensor de lluvia** tuvo una **ligera sensibilidad excesiva**.  
  - La **cobertura de la WLAN es reducida**, por lo que su efectividad depende de la proximidad del usuario al sistema.  
  - La capacidad del **ESP32 para almacenar datos históricos** es limitada, lo que sugiere la necesidad de una **optimización en la gestión de memoria**.  

- **Tiempo de respuesta crítico**:  
  - La **notificación de crecida se generó en menos de un segundo**, lo que cumple con el requisito de **alerta temprana**.  
# 8. Autoevaluación del Protocolo de Pruebas

La validación del sistema IoT de detección de crecidas de ríos se realizó mediante un **protocolo de pruebas estructurado**, evaluando la **efectividad y confiabilidad** del hardware, software y la conectividad. En esta sección se analiza la adecuación del protocolo utilizado, identificando **fortalezas y posibles mejoras**.

---

## 8.1. Fortalezas del Protocolo de Pruebas

✔ **Cobertura Integral**: Se evaluaron todos los componentes del sistema (**sensores, actuadores, conectividad y servidor web embebido**).  

✔ **Reproducibilidad**: Se diseñaron pruebas con condiciones **controladas** para replicar el comportamiento del sistema en diferentes escenarios.  

✔ **Tiempo de Respuesta Medido**: Se cuantificó la **latencia** en la detección y notificación de eventos, asegurando que el sistema cumpla con los requisitos de **alerta temprana**.  

✔ **Pruebas en Diferentes Ambientes**: Se realizaron pruebas en entornos con **distintas condiciones de humedad y lluvia**, evaluando la **sensibilidad del sensor de lluvia** y la estabilidad de la **conectividad WLAN**.  

✔ **Carga del Servidor Web Embebido**: Se verificó el **rendimiento del tablero de control**, garantizando una **visualización fluida en tiempo real**.  

---

## 8.2. Limitaciones y Oportunidades de Mejora

❌ **Cobertura WLAN Reducida**  
- **Problema**: La prueba de conectividad mostró un alcance limitado de **15 metros**, lo cual puede restringir la accesibilidad al **tablero de control** en zonas más amplias.  
- **Posible mejora**: Evaluar la integración de un **repetidor de señal Wi-Fi** o el uso de **protocolos de comunicación alternativos** para ampliar el rango.  

❌ **Sensibilidad del Sensor de Lluvia**  
- **Problema**: Se detectó una **ligera sensibilidad excesiva** en ambientes con **alta humedad sin lluvia real**.  
- **Posible mejora**: Implementar un **filtrado de datos en el software** para reducir **falsas detecciones**.  

❌ **Capacidad de Almacenamiento del ESP32**  
- **Problema**: La memoria interna del microcontrolador es **limitada** para almacenar **datos históricos prolongados**.  
- **Posible mejora**: Implementar **almacenamiento externo** mediante una **tarjeta SD** o una **base de datos local en otro dispositivo**.  

❌ **Condiciones de Prueba en Entorno Real**  
- **Problema**: Aunque el sistema fue probado en **condiciones controladas**, no se ha validado en un **entorno real con flujo de río y eventos climáticos extremos**.  
- **Posible mejora**: Implementar una fase de **pruebas en campo** con sensores instalados en una **ubicación real** y supervisión prolongada.  

---

## 8.3. Conclusiones

El protocolo de pruebas permitió validar la **funcionalidad del sistema** y detectar **mejoras clave** para optimizar su rendimiento.  

✅ **A pesar de algunas limitaciones, el sistema cumplió con los requerimientos de detección y notificación en tiempo real, demostrando su viabilidad para la monitorización de crecidas en ríos.**  

Se recomienda:  
- **Realizar pruebas en condiciones reales.**  
- **Considerar mejoras en la conectividad y el almacenamiento de datos** para aumentar la escalabilidad del proyecto.  

# 9. Conclusiones, Retos y Trabajo Futuro

## 9.1. Conclusiones

El desarrollo del sistema IoT para la **detección de crecidas de ríos en Colombia** permitió diseñar e implementar una solución basada en **ESP32, sensor de lluvia, sensor ultrasónico y un tablero de control web embebido**. Durante el proceso se lograron los siguientes hitos:

✅ **Monitorización en tiempo real** de la presencia de lluvia y el nivel del agua con una **precisión aceptable**.  

✅ **Notificación inmediata** a través de **alarmas in situ** y el **tablero de control local**, asegurando una **respuesta rápida ante eventos críticos**.  

✅ **Validación de la conectividad del ESP32** en una **WLAN con un alcance de 15 metros**, permitiendo la **visualización de datos en tiempo real** dentro del rango definido.  

✅ **Baja latencia (<1s)** en la detección y transmisión de datos, asegurando **eficiencia en el contexto de alerta temprana**.  

⚠ **Limitaciones Identificadas**:  
A pesar de estas ventajas, se detectaron **restricciones en la cobertura de red, capacidad de almacenamiento y sensibilidad del sensor de lluvia**, representando **áreas clave para optimización en futuras versiones**.  

---

## 9.2. Retos Presentados Durante el Desarrollo del Proyecto

El desarrollo del prototipo presentó varios **desafíos técnicos y operativos**:

### 🔹 Optimización de Sensores  
- La calibración del **sensor de lluvia** fue **compleja**, ya que reaccionaba a **alta humedad sin presencia real de lluvia**.  
- Se requirió ajustar **umbrales y filtros en software** para minimizar **falsas detecciones**.  

### 🔹 Conectividad y Alcance de la WLAN  
- El **ESP32** tiene un **alcance de red limitado (15m)**, lo que restringe la accesibilidad al **tablero de control**.  
- Se evaluó la posibilidad de integrar **repetidores de señal** o cambiar a otro **protocolo de comunicación**.  

### 🔹 Limitaciones en el Almacenamiento de Datos  
- El **ESP32** tiene **memoria interna reducida**, dificultando la **gestión de datos históricos**.  
- Se analizó la opción de almacenamiento en **tarjeta SD** o **base de datos externa**.  

### 🔹 Pruebas en Entornos Simulados vs. Reales  
- Las pruebas se realizaron en un **tanque de simulación**, lo que **no refleja con total precisión** las condiciones de un **río con caudal real**.  
- Se requiere una **validación en campo** para obtener datos **más representativos**.  

---

## 9.3. Trabajo Futuro

Para mejorar la **escalabilidad y precisión** del sistema, se proponen las siguientes **mejoras**:

### ✔ Ampliación de la Conectividad  
- **Integración de módulos LoRa o NB-IoT** para ampliar la **cobertura de transmisión de datos**.  
- Evaluación de una **arquitectura híbrida con almacenamiento en la nube** para acceso remoto.  

### ✔ Optimización del Sensor de Lluvia  
- Implementación de **filtros de software** para reducir **falsas detecciones** por **humedad ambiental**.  
- Evaluación de sensores alternativos como **sensores ópticos o de conductividad**.  

### ✔ Almacenamiento de Datos  
- Incorporación de una **tarjeta SD** o una **base de datos local** para gestionar el **historial de eventos**.  

### ✔ Pruebas en Campo  
- **Despliegue del sistema en una ubicación real** para medir su **rendimiento en condiciones naturales**.  
- Evaluación de la **resistencia de los componentes** ante **exposición prolongada a la intemperie**.  

---

🚀 **Estas mejoras permitirán incrementar la precis

## 10. Referencias  

[1] IDEAM, "Riesgo por inundaciones en Colombia", Instituto de Hidrología, Meteorología y Estudios Ambientales, 2021.  
[2] UNGRD, "Análisis de desastres naturales en Colombia: Impacto de las lluvias extremas", Unidad Nacional para la Gestión del Riesgo de Desastres, 2020.  
[3] A. Rodríguez y J. Pérez, "Aplicaciones del Internet de las Cosas en la detección temprana de desastres naturales", Revista de Tecnología y Sociedad, vol. 15, no. 3, pp. 45-60, 2022.  
[4] Espressif Systems, “ESP32 Technical Reference Manual”, 2022. [Online]. Available: https://www.espressif.com/. [Accessed: Mar. 2025].
 ## 11. Anexos 
### 11.1 Codigo Utilizado 
```cpp
#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// Configuración de red WiFi
const char* ssid = "";
const char* password = "";

// Inicialización del servidor web
WebServer server(80);

// Dirección I2C de la pantalla LCD
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Definición de pines para sensores y actuadores
const int trigPin = 5;
const int echoPin = 18;
const int sensorAnalogPin = 35;
const int sensorDigitalPin = 34;
const int buzzerPin = 25;

// Parámetros ajustados
const int umbralLluvia = 2000; // Ajuste basado en datos invertidos
const int umbralCrecida = 13;  // Umbral para activar la alarma

// Variables compartidas entre tareas
volatile int distancia = 0;
volatile int sensorAnalogValue = 0;
volatile int sensorDigitalValue = 0;
volatile bool alarma = false;
volatile bool llueve = false;

// Función para medir la distancia con el sensor ultrasónico
int medirDistancia() {
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    long duration = pulseIn(echoPin, HIGH);
    return duration * 0.034 / 2; // Conversión a cm
}

// Función para leer el valor promedio del sensor analógico
int leerSensorAnalogicoPromedio(int pin) {
    int suma = 0;
    for (int i = 0; i < 10; i++) {
        suma += analogRead(pin);
        delay(10); // Pequeño retardo entre lecturas
    }
    return suma / 10; // Valor promedio
}

// Tarea para realizar las mediciones
void tareaMediciones(void* parameter) {
    for (;;) {
        sensorAnalogValue = leerSensorAnalogicoPromedio(sensorAnalogPin);
        sensorDigitalValue = digitalRead(sensorDigitalPin);

        // Determinar si está lloviendo
        llueve = (sensorAnalogValue < umbralLluvia || sensorDigitalValue == 0);

        // Calcular distancia
        distancia = medirDistancia();

        // Determinar si la alarma debe activarse
        alarma = llueve && (distancia > 0 && distancia < umbralCrecida);

        // Mostrar valores en la consola
        Serial.print("Lluvia (Analog): ");
        Serial.print(sensorAnalogValue);
        Serial.print(" | Lluvia (Digital): ");
        Serial.print(sensorDigitalValue);
        Serial.print(" | Llueve: ");
        Serial.print(llueve ? "SI" : "NO");
        Serial.print(" | Distancia: ");
        Serial.print(distancia);
        Serial.print(" cm | Alarma: ");
        Serial.println(alarma ? "ACTIVADA" : "DESACTIVADA");

        delay(1000); // Esperar un segundo entre actualizaciones
    }
}

// Tarea para actualizar la pantalla LCD
void tareaLCD(void* parameter) {
    for (;;) {
        lcd.clear();
        if (llueve) {
            lcd.setCursor(0, 0);
            lcd.print("Esta lloviendo");
            lcd.setCursor(0, 1);
            lcd.print("Dist rio: ");
            lcd.print(distancia);
            lcd.print(" m");

            if (alarma) {
                lcd.clear();
                lcd.setCursor(0, 0);
                lcd.print("ALERTA! Crecida");
                lcd.setCursor(0, 1);
                lcd.print("en el rio!");
                tone(buzzerPin, 1000);
                delay(500);
                noTone(buzzerPin);
            } else {
                noTone(buzzerPin);
            }
        } else {
            lcd.setCursor(0, 0);
            lcd.print("No esta");
            lcd.setCursor(0, 1);
            lcd.print("lloviendo :)");
            noTone(buzzerPin);
        }
        delay(1000); // Actualización cada segundo
    }
}

void setup() {
    Serial.begin(115200);

    // Configurar conexión WiFi
    WiFi.begin(ssid, password);
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }
    Serial.println("\nConectado a WiFi 🛜");
    Serial.print("IP local: ");
    Serial.println(WiFi.localIP());

    // Configuración del servidor web
    server.on("/", []() {
        String html = "<html><head><style>";
        html += "body { font-family: Arial; text-align: center; background-color: #f4f4f4; }";
        html += "#container { transition: background-color 0.5s; padding: 20px; border-radius: 10px; box-shadow: 0px 0px 10px rgba(0,0,0,0.1); background-color: white; }";
        html += "canvas { max-width: 100%; }";
        html += "</style></head><body>";
        html += "<div id='container'>";
        html += "<h2>Monitor de Crecidas</h2>";
        html += "<p>Distancia del rio: <span id='distancia'>Cargando...</span></p>";
        html += "<p>Estado de lluvia: <span id='lluviaEstado'>Cargando...</span></p>";
        html += "<canvas id='graficoDistancia'></canvas>";
        html += "<canvas id='graficoLluvia'></canvas>";
        html += "<canvas id='graficoAlarma'></canvas>";
        html += "</div>";
        html += "<script src='https://cdn.jsdelivr.net/npm/chart.js'></script>";
        html += "<script>";
        html += "let chartDistancia = new Chart(document.getElementById('graficoDistancia').getContext('2d'), {";
        html += "type: 'line', data: { labels: [], datasets: [{ label: 'Distancia (m)', data: [], borderColor: 'blue', fill: false }] }, options: { responsive: true }";
        html += "});";
        html += "let chartLluvia = new Chart(document.getElementById('graficoLluvia').getContext('2d'), {";
        html += "type: 'line', data: { labels: [], datasets: [{ label: 'Nivel de lluvia (Invertido)', data: [], borderColor: 'green', fill: false }] }, options: { responsive: true }";
        html += "});";
        html += "let chartAlarma = new Chart(document.getElementById('graficoAlarma').getContext('2d'), {";
        html += "type: 'doughnut', data: { labels: ['Activada', 'Desactivada'], datasets: [{ data: [0, 1], backgroundColor: ['#FF0000', '#00FF00'] }] }, options: { responsive: true, cutout: '70%' }";
        html += "});";
        html += "setInterval(() => {";
        html += "fetch('/datos').then(res => res.json()).then(data => {";
        html += "document.getElementById('distancia').innerText = data.distancia + ' m';";
        html += "document.getElementById('lluviaEstado').innerText = data.estadoLluvia;";
        html += "chartDistancia.data.labels.push(new Date().toLocaleTimeString());";
        html += "chartDistancia.data.datasets[0].data.push(data.distancia);";
        html += "chartDistancia.update();";
        html += "chartLluvia.data.labels.push(new Date().toLocaleTimeString());";
        html += "chartLluvia.data.datasets[0].data.push(4000 - data.lluvia);"; // Invertir valores
        html += "chartLluvia.update();";
        html += "chartAlarma.data.datasets[0].data = data.alarma ? [1, 0] : [0, 1];";
        html += "chartAlarma.update();";
        html += "document.getElementById('container').style.backgroundColor = data.alarma ? '#ffcccc' : 'white';"; // Fondo dinámico
        html += "});";
        html += "}, 1000);";
        html += "</script></body></html>";
        server.send(200, "text/html", html);
    });

    server.on("/datos", []() {
        String json = "{";
        json += "\"distancia\":" + String(distancia) + ",";
        json += "\"lluvia\":" + String(sensorAnalogValue) + ",";
        json += "\"estadoLluvia\":\"" + String(llueve ? "Lloviendo" : "No llueve") + "\",";
        json += "\"alarma\":" + String(alarma);
        json += "}";
        server.send(200, "application/json", json);
    });

    server.begin(); // Inicia el servidor web

    // Configuración de pines
    pinMode(trigPin, OUTPUT);
    pinMode(echoPin, INPUT);
    pinMode(sensorAnalogPin, INPUT);
    pinMode(sensorDigitalPin, INPUT);
    pinMode(buzzerPin, OUTPUT);

    // Inicialización de la pantalla LCD
    lcd.init();
    lcd.backlight();
    lcd.print("Inicializando...");
    delay(1000);
    lcd.clear();

    // Crear tareas con FreeRTOS
    xTaskCreate(tareaMediciones, "Mediciones", 10000, NULL, 1, NULL);
    xTaskCreate(tareaLCD, "LCD Update", 10000, NULL, 1, NULL);
}

void loop() {
    server.handleClient(); //
}
```cpp
### 11.2 Repartimiento de Roles 
[Diseño en Canva](https://www.canva.com/design/DAGiThDCK04/XD4tOGMC7qhHAoU8QwvT3g/edit?utm_content=DAGiThDCK04&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

