[README.md](https://github.com/user-attachments/files/28686823/README.md)
## Hi there 👋

<!--
**SueroMed/SueroMed** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:
# SueroMed

> **Diseño y estudio de viabilidad de una bomba de infusión OpenSource de bajo coste**
>
> Trabajo de Fin de Grado — Ciclo Formativo de Grado Superior en Electromedicina Clínica
> IES Federica Montseny · Curso académico 2025–2026

SueroMed es una bomba de infusión de suero de bajo coste y diseño abierto. El dispositivo mide el peso del suero colgado de una célula de carga, calcula el porcentaje restante y el caudal de goteo, regula el flujo mediante un motor paso a paso que actúa sobre el tubo del equipo de infusión, e informa del estado del tratamiento de forma local (pantalla OLED), por aplicación Android vía WiFi y mediante alertas por SMS. El objetivo es ofrecer una alternativa replicable y auditable a las bombas comerciales (que cuestan entre 1.500 y 4.000 €) para entornos con recursos limitados, manteniendo el coste de materiales por debajo de los 40 €.

> ⚠️ **Aviso importante:** SueroMed es un prototipo **no certificado**. Su uso está limitado a entornos de demostración, investigación y emergencia. **No debe utilizarse en pacientes reales** en un entorno clínico hospitalario. No cumple (todavía) con la certificación CE conforme al MDR ni con las normas IEC 60601 / ISO 13485.

---

## Descripción

El sistema se organiza alrededor de un microcontrolador **ESP32**, que actúa como cerebro del dispositivo:

- **Medición:** el suero cuelga de una célula de carga, cuya señal amplifica y digitaliza el módulo **HX711** (ADC de 24 bits). A partir del peso, el firmware calcula el porcentaje restante y el caudal en mL/h.
- **Actuación:** un motor paso a paso **NEMA 17** controlado por el driver silencioso **TMC2209** mueve un mecanismo oclusor (excéntrica impresa en 3D) que comprime el tubo del equipo de goteo para regular el caudal.
- **Interfaz local:** una pantalla **OLED SSD1306** muestra peso, porcentaje, caudal y avisos. Un pulsador permite tarar y silenciar alarmas sin necesidad del móvil.
- **Conectividad dual:** WiFi integrado en el ESP32 (comunicación con la app por WebSocket, descubrimiento por mDNS como `sueromed.local`) y módulo GSM **SIM800L** para enviar alertas por SMS cuando el suero baja de un umbral configurable.
- **Alarma sonora:** un buzzer activo emite pitidos cuya cadencia aumenta a medida que desciende el nivel de suero, siguiendo la filosofía de la norma IEC 60601-1-8.

El proyecto abarca el diseño completo: hardware, firmware del ESP32, aplicación Android, análisis de alternativas técnicas y estudio económico.

## Requisitos

### Hardware
- Microcontrolador ESP32 DevKit v1
- Célula de carga (hasta 2 kg) + módulo HX711
- Motor paso a paso NEMA 17 + driver TMC2209
- Pantalla OLED SSD1306 0,96" (I2C)
- Módulo GSM SIM800L (requiere tarjeta SIM con cobertura 2G, no incluida)
- Alimentación USB-C con señuelo Power Delivery (12 V) + 2× reguladores Mini360 (5 V y 3,3 V)
- Buzzer activo + transistor BC547 + resistencia 1 kΩ + diodo 1N4148
- Carcasa, excéntrica y soporte de galga impresos en 3D (ABS)

### Software de desarrollo
- **Firmware:** Arduino IDE (o PlatformIO) con soporte para placas ESP32
- **App:** Android Studio (proyecto en Kotlin, compatible de Android 7 / API 24 a Android 14 / API 34)
- **CAD:** FreeCAD para el diseño de las piezas 3D

### Librerías del firmware
`HX711` (báscula) · `TMCStepper` (motor) · `U8g2` (pantalla OLED) · `ESPAsyncWebServer` + `AsyncWebSocket` (comunicación)

## Instalación

### Firmware (ESP32)
```bash
# Clonar el repositorio
git clone https://github.com/SueroMed/SueroMed.git
cd SueroMed/firmware
```
1. Abrir el proyecto del firmware en Arduino IDE o PlatformIO.
2. Instalar las librerías indicadas en la sección de requisitos desde el gestor de librerías.
3. Seleccionar la placa **ESP32 Dev Module** y el puerto correspondiente.
4. Compilar y subir el firmware al ESP32.

### Aplicación Android
1. Abrir la carpeta `app-android/` en Android Studio.
2. Sincronizar las dependencias de Gradle (incluye `OkHttp 4.12`).
3. Compilar el APK e instalarlo en un dispositivo con Android 7 o superior.

## Uso

La configuración inicial completa, con capturas de pantalla, está detallada en el **Anexo B** de la memoria. En resumen:

1. Al encenderse por primera vez, el ESP32 crea una red WiFi propia (SSID **SueroMed**, sin acceso a Internet).
2. Conéctate a esa red desde el móvil y abre la app SueroMed.
3. En la pestaña **Ajustes**, introduce la IP del dispositivo (`192.168.4.1`) y pulsa **Conectar**.
4. Busca las redes WiFi disponibles (banda 2,4 GHz), selecciona la tuya, introduce la contraseña y pulsa **Guardar WiFi en dispositivo**.
5. El dispositivo se reinicia y se conecta a tu red doméstica. Reconéctate a esa misma red y accede a la IP que muestra la pantalla del SueroMed.
6. Configura el número de teléfono para las alertas SMS y los parámetros del buzzer.

Funciones principales de la app (cuatro pestañas):
- **Estado:** peso, porcentaje y caudal en tiempo real.
- **Calibración:** tara, calibración con peso patrón conocido, gestión de perfiles y modo báscula de diagnóstico.
- **Ajustes:** configuración WiFi, número y umbral para alertas SMS, parámetros del motor.
- **Alarma:** activación, umbral y cadencia del buzzer, con vista previa y botón de prueba.

## Estructura del proyecto

```
SueroMed/
├── firmware/          # Firmware del ESP32 (Arduino / C++)
├── app-android/       # Aplicación Android nativa (Kotlin)
├── hardware/          # Esquemas eléctricos y lista de materiales (BOM)
│   ├── cad/           # Modelos FreeCAD (carcasa, excéntrica, soporte de galga)
│   └── stl/           # Archivos imprimibles en 3D
├── docs/              # Memoria del TFG, datasheets y manuales
└── README.md
```

## Tecnologías

- **Firmware:** C++ sobre el entorno Arduino para ESP32 (arquitectura no bloqueante basada en `millis()`, comunicación por WebSocket con mensajes JSON)
- **Aplicación móvil:** Kotlin nativo para Android (WebSocket con OkHttp, persistencia con DataStore, gráficos sobre Canvas)
- **Diseño mecánico:** FreeCAD e impresión 3D en ABS
- **Comunicaciones:** WiFi 802.11 b/g/n, mDNS, GSM (comandos AT al SIM800L)
- **Herramientas:** todas OpenSource (Arduino, KiCad, FreeCAD)

## Resultados

El estudio concluye que el proyecto es **viable técnica y económicamente**. Según el análisis de componentes y los cálculos de diseño:

| Parámetro | Resultado esperado | Criterio |
|---|---|---|
| Precisión de la báscula | ±3–5 g | ≤ ±5 g |
| Linealidad de la calibración | R² > 0,99 | R² ≥ 0,99 |
| Error de caudal | < 5 % | ≤ 5 % |
| Tiempo de envío del SMS | 4–6 s | ≤ 10 s |
| Reconexión automática al WiFi | < 10 s | ≤ 15 s |

- **Coste de materiales:** ≈ 39 € (frente a los 1.500–4.000 € de una bomba comercial).
- **Coste de fabricación por unidad replicada:** ≈ 53 €.
- **PVP estimado:** ≈ 60 €, una reducción de coste de entre 25 y 65 veces.

El único objetivo pendiente de una fase posterior es la implementación de la comunicación segura con **mTLS**, que en este trabajo se aborda a nivel de diseño documentado.

## Documentación

La memoria completa del TFG está disponible en [`docs/`](docs/), e incluye los antecedentes, la justificación, la descripción técnica detallada del hardware y el firmware, el análisis de alternativas, el presupuesto y los anexos (datasheet de la célula de carga y manual de configuración de la app).

## Autor

**Pedro Pablo Abarca Selvi**
- Repositorio: https://github.com/SueroMed

## Licencia

Este proyecto se publica bajo licencia abierta para permitir su revisión, mejora y replicación por la comunidad. Consulta el archivo [`LICENSE`](LICENSE) para más detalles.

El proyecto se alinea con los Objetivos de Desarrollo Sostenible **ODS 3** (salud y bienestar), **ODS 10** (reducción de las desigualdades) y **ODS 12** (producción y consumo responsables).

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
