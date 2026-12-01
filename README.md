# SIRAM-IoT · Sistema de Riego Automatizado

Proyecto universitario de riego automático para macetas grandes (3–4 plantas) en departamentos.

**Página web en vivo:** [https://TU_USUARIO.github.io/SIRAM-IoT/](https://aldayervargas.github.io/SIRAM-IoT/)

## Componentes
- ESP32 DevKitC V4
- Sensor DHT11 (temperatura y humedad del aire)
- Sensor capacitivo de humedad del suelo v2.0
- Flotador ZP4510 (nivel de agua del tanque)
- Microbomba 5 V DC con MOSFET IRLZ44N y diodo 1N5822
- LED RGB de cátodo común
- Fuente 5 V / 3 A con interruptor general

## Estructura
| Carpeta / archivo | Contenido |
|---|---|
| `index.html` | Panel web de monitoreo (lee los datos desde Supabase en tiempo real) |
| `firmware/siram_iot/` | Código del ESP32 (Arduino IDE) |
| `supabase/schema.sql` | Tablas, seguridad y funciones de la base de datos |

## Funcionamiento
1. El ESP32 lee los sensores cada 2.5 s y decide el riego localmente.
2. Cada 30 s envía una lectura a Supabase por HTTPS.
3. La página web muestra los datos y se actualiza sola.

## Seguridad
- `secrets.h` (WiFi y token del dispositivo) **no se publica**. Usa `secrets.example.h` como plantilla.
- La clave *publishable* de Supabase que aparece en `index.html` es pública por diseño:
  las políticas RLS solo permiten **leer** las lecturas. Escribir requiere el token del dispositivo.
