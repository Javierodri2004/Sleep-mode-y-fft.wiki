# *Análisis de Modo de Bajo Consumo (Sleep Mode) y Transformada Rápida de Fourier (FFT)*

Integrantes:

* Garcia Rodríguez Javier Rodrigo
* Náchez Sánchez Haziel Enrique
* Montes Arellano Hiram David
* Zanella Camacho Ana Paula

##  Descripción General
Este proyecto se enfoca en la configuración de un ESP32 para operar en modo de bajo consumo (Sleep Mode) y en la implementación de la Transformada Rápida de Fourier (FFT) para analizar señales de frecuencia. En el modo Sleep, el ESP32 optimiza el consumo de energía cuando no es necesario procesar datos activamente, y se "despierta" en intervalos programados o bajo condiciones específicas para realizar mediciones y análisis.
La FFT permite descomponer una señal de entrada en sus componentes de frecuencia, lo cual es útil para analizar señales que el ESP32 obtiene en el tiempo y extraer información de frecuencia con eficiencia.

## Requisitos
Para implementar este proyecto, se utilizan las siguientes bibliotecas:
•	WiFi.h, WiFiClient.h: Para habilitar la conectividad Wi-Fi en el ESP32.
•	WebServer.h: Configura el servidor web para manejar solicitudes HTTP.
•	ESPmDNS.h: Permite acceder al ESP32 mediante un nombre de dominio local.
•	arduinoFFT.h: Realiza el procesamiento de señales FFT.
•	esp_sleep.h: Controla el modo de bajo consumo del ESP32.

## Componentes Necesarios

- **Arduino** (por ejemplo, Arduino Uno, ESP8266, ESP32, etc.)
- **LCD 16x2** (con interfaz paralelo)
- **Sensor de señal analógica** (por ejemplo, un generador de señales o un sensor de voltaje)
- **Botón de interrupción** (para el modo de suspensión)
- **Resistencia de Pull-up** (para el botón)
- **Bibliotecas**:
  - `arduinoFFT`
  - `LiquidCrystal`
  - `LowPower` (si usas un Arduino que lo soporte)
## Conexiones

- Conecta un LCD 16x2 a los pines digitales 11, 10, 9, 8, 7 y 6 del Arduino.
- Conecta una señal analógica al pin A0.
- Conecta un botón al pin 2 para activar el modo de suspensión.
- Conecta un LED al pin 13 (opcional).
<img src="https://github.com/user-attachments/assets/84f03d34-8945-4c87-9dee-98539ed088d8" width=30% height=30%>

## Funcionamiento
### 1. **Modo Activo**
En el modo activo, el Arduino lee las muestras de la señal analógica, aplica la FFT y muestra la frecuencia dominante en la pantalla LCD. Los resultados también se pueden obtener de forma periódica a través de un servidor web.

### 2. **Modo de Suspensión**
Cuando se presiona el botón configurado, el Arduino entra en un modo de suspensión, donde se apaga el LCD y el microcontrolador entra en bajo consumo. Después de un breve retraso, el dispositivo se apaga completamente y se puede reactivar presionando el botón nuevamente.

### 3. **Servidor Web (opcional)**
Si el proyecto utiliza un **ESP8266** o **ESP32**, un servidor web puede ser configurado para mostrar los resultados de la frecuencia en tiempo real. El servidor responde a solicitudes de la página principal y de datos de frecuencia.
## Resultado
### Nota: Solo funciona para frecuencias <80 Hz.
<img src="https://github.com/user-attachments/assets/ad2cd7e0-44ab-412d-9590-dd1af723e3e6" width=30% height=30%>

  

## Código del Proyecto

### Código para Arduino (con LCD y FFT):

```cpp
#include "arduinoFFT.h"
#include <LiquidCrystal.h>
#include <LowPower.h>

arduinoFFT FFT = arduinoFFT();  // Crear objeto FFT

const uint16_t samples = 64;  // Número de muestras (debe ser potencia de 2)
const double samplingFrequency = 120;  // Frecuencia de muestreo
double vReal[samples];
double vImag[samples];

LiquidCrystal lcd(11, 10, 9, 8, 7, 6);  // Configuración del LCD

#define SCL_INDEX 0x00
#define SCL_TIME 0x01
#define SCL_FREQUENCY 0x02
#define SCL_PLOT 0x03

const int analogPin = A0;  // Pin de la señal analógica
const int sleepButton = 2;  // Pin del botón para el modo de suspensión
const int powerLCD = 13;  // Pin para controlar la alimentación del LCD
bool sleepMode = false;  // Control del modo de suspensión
int count = 0;  // Contador de pulsaciones

void setup() {
  Serial.begin(9600);
  lcd.begin(16, 2);
  lcd.setCursor(0, 0);
  lcd.print("FFT");
  delay(2000);

  pinMode(13, OUTPUT);  // Configurar pin de salida
  digitalWrite(13, LOW);  // Apagar el LED
  pinMode(analogPin, INPUT);
  pinMode(sleepButton, INPUT_PULLUP);  // Botón con resistencia pull-up
  pinMode(powerLCD, OUTPUT);
  digitalWrite(powerLCD, HIGH);
  attachInterrupt(digitalPinToInterrupt(sleepButton), enterSleepMode, FALLING);  // Configurar interrupción para el botón
}

void loop() {
  if (sleepMode) {
    if (count == 1) {
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Sleep");
      delay(1000);
      lcd.clear();
      digitalWrite(powerLCD, LOW);
      LowPower.powerDown(SLEEP_FOREVER, ADC_OFF, BOD_OFF);
      digitalWrite(powerLCD, HIGH);
    }
  }

  // Leer datos de la señal analógica
  for (uint16_t i = 0; i < samples; i++) {
    vReal[i] = analogRead(analogPin);  // Leer la señal
    vImag[i] = 0.0;  // Inicializar la parte imaginaria en cero
  }

  // Aplicar la ventana Hamming
  FFT.Windowing(vReal, samples, FFT_WIN_TYP_HAMMING, FFT_FORWARD);

  // Calcular la FFT
  FFT.Compute(vReal, vImag, samples, FFT_FORWARD);

  // Calcular las magnitudes
  FFT.ComplexToMagnitude(vReal, vImag, samples);

  // Determinar el pico mayor
  double x = FFT.MajorPeak(vReal, samples, samplingFrequency);

  // Mostrar la frecuencia dominante en el LCD
  lcd.setCursor(0, 0);
  lcd.print("Frec: ");
  lcd.print(x);
  lcd.print(" Hz");

  delay(500);  // Esperar antes de repetir
}

void enterSleepMode() {
  count++;
  sleepMode = true;
  if (count > 2) {
    count = 1;
  }
}

