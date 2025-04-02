# Configuración del WiFi en Wio Terminal: Actualización del Seeed SAMD Core

**Última actualización**: {{Fecha}}  
**Autores**: {{Tu equipo}}  

---

## Resumen 

Para habilitar el **WiFi en el Wio Terminal**, es **obligatorio** actualizar el núcleo de Arduino **Seeed SAMD** a la versión **1.8.1** (o superior). Esta actualización incluye controladores críticos para el módulo **ESP32**, correcciones de errores y soporte para protocolos modernos.

---

## Advertencias

{{< admonition type="warning" title="¡No ignores esto!" >}}
- Versiones del core **<1.8.1** causarán errores como `'rpcWiFi.h' not found`.
- En **Windows 11/macOS Sonoma**, la actualización evita fallos de drivers USB.
{{< /admonition >}}

---

## Requisitos previos

- **Arduino IDE ≥2.3.0** ([Descargar](https://www.arduino.cc/en/software)).
- **Cable USB-C** de datos (no solo carga).
- Conexión a Internet estable.

---

## Instalación del Seeed SAMD Core 1.8.1

### Paso 1: Actualizar el Arduino IDE
1. Abre el Arduino IDE.
2. Ve a **Help → Check for Updates**.
3. Reinicia el IDE después de actualizar.

{{< admonition type="tip" >}}
**Linux**: Ejecuta `sudo chmod a+rw /dev/ttyACM0` para permisos de puerto.
{{< /admonition >}}

---

### Paso 2: Instalar el núcleo Seeed SAMD
1. **Tools → Board → Boards Manager**.
2. Busca **"Wio Terminal"**.
3. Selecciona **versión 1.8.1** → Haz clic en **Install**.

![Buscar Wio Terminal en Boards Manager](https://example.com/screenshot-boards-manager.png)

---

### Paso 3: Verificar instalación
1. **Tools → Board → Seeed SAMD Boards → Wio Terminal**.
2. Confirma en **Boards Manager** que la versión sea **1.8.1 Installed**.

{{< admonition type="danger" >}}
**Error común**: Si el IDE no detecta el Wio Terminal:
- Reinicia el IDE.
- Reinstala drivers USB desde [aquí](https://wiki.seeedstudio.com/Wio-Terminal-Getting-Started/).
{{< /admonition >}}

---

## Actualización de bibliotecas

Actualiza estas bibliotecas desde **Library Manager** (`Sketch → Include Library → Manage Libraries`):

| Biblioteca            | Versión mínima |
|-----------------------|----------------|
| `rpcWiFi`             | 1.0.6          |
| `Seeed_Arduino_FS`    | 2.1.1          |

---

## Solución de problemas

### Error: "Failed to connect to ESP32"
1. Verifica que el core sea **1.8.1**.
2. Prueba este código:
```cpp
#include <rpcWiFi.h>
void setup() {
  Serial.begin(115200);
  WiFi.begin("SSID", "PASSWORD");
  while (WiFi.status() != WL_CONNECTED) delay(500);
  Serial.print("IP: "); 
  Serial.println(WiFi.localIP());
}
void loop() {}