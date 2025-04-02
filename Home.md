# Configuración de WiFi en Wio Terminal: Guía de Actualización del Seeed SAMD Core

![Wio Terminal WiFi](https://example.com/wio-terminal-wifi-image.jpg)  
*(Imagen ilustrativa del Wio Terminal)*

---

## 📌 Resumen rápido
Para **activar el WiFi** en el Wio Terminal, debes actualizar el núcleo **Seeed SAMD** a la versión **1.8.1+**. Esta guía explica cómo hacerlo paso a paso, con soluciones a errores comunes.

---

## ⚠️ Advertencias críticas
> ### ❗¡No ignores esto!  
> - **Versiones antiguas del core (<1.8.1)** causarán errores como `'rpcWiFi.h' not found`.  
> - Si usas **Windows 11/macOS recientes**, necesitas drivers actualizados.  
> - **Cable USB defectuoso** puede simular fallos de instalación.

---

## 📋 Requisitos previos
- [Arduino IDE 2.3.0+](https://www.arduino.cc/en/software) instalado.
- **Cable USB-C** de datos (no solo carga).
- Conexión a Internet estable.

---

## 🔧 Instalación paso a paso

### 1. Actualizar Arduino IDE
1. Abre el Arduino IDE.
2. Ve a **`Help > Check for Updates`**.
3. Reinicia el IDE después de actualizar.

> 💡 **Tip para Linux**  
> Ejecuta esto para permisos de puerto:  
> ```bash
> sudo chmod a+rw /dev/ttyACM0
> ```

---

### 2. Instalar el núcleo Seeed SAMD 1.8.1
1. En el IDE, navega a:  
   **`Tools > Board > Boards Manager`**.  
   ![Boards Manager](https://example.com/boards-manager-screenshot.png)
2. Busca **"Wio Terminal"**.
3. Selecciona **versión 1.8.1** → Haz clic en **Install**.

> ⚠️ **Nota importante**  
> Si el IDE no detecta la placa después de instalar:  
> - Reinicia el IDE.  
> - [Descarga drivers USB aquí](https://wiki.seeedstudio.com/Wio-Terminal-Getting-Started/).

---

### 3. Actualizar bibliotecas obligatorias
Ve a **`Sketch > Include Library > Manage Libraries`** y actualiza:

| **Biblioteca**       | **Versión mínima** | **Función**               |
|----------------------|--------------------|---------------------------|
| `rpcWiFi`            | 1.0.6              | Conexión WiFi/Bluetooth   |
| `Seeed_Arduino_FS`   | 2.1.1              | Sistema de archivos       |
| `WioTFT`             | 1.0.0              | Control de pantalla       |

---

## 🚨 Solución de errores comunes

### Error: **"Failed to connect to ESP32"**
1. Verifica que el core sea **1.8.1**.
2. Prueba este código de diagnóstico:
```cpp
#include <rpcWiFi.h>

void setup() {
  Serial.begin(115200);
  WiFi.begin("SSID", "PASSWORD");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nConectado!");
}

void loop() {}