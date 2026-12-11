# Design System & Strategy — Tarly

## 1. Branding y logotipo

* **Concepto:** Tarly toma como referencia al estornino (*starling*), un ave pequeña capaz de coordinarse en grandes bandadas con mínimo esfuerzo. Representa la esencia del proyecto: monitorización ligera, rápida y sin elementos innecesarios.
* **Personalidad de marca:** **Ligero**, **Ágil**, **Sincronizado** y **Adaptable**.
* **Tono de comunicación:** Claro, directo y sin rodeos. Los mensajes informan con precisión qué ocurre y qué acción puede realizar el usuario.
* **Logotipo:** Emblema del estornino en vuelo de estética minimalista y élfica con una paleta cerrada de 3 colores:
  * **Azul noche (`#0F172A`):** cuerpo y trazo principal.
  * **Plata (`#CBD5E1`):** detalles del plumaje.
  * **Oro pálido (`#D4B978`):** puntos luminosos y acento de marca.
* **Usos del logotipo:**
  * *Completo (emblema + texto):* pantalla de inicio de sesión, portada y documentación.
  * *Reducido (solo icono):* favicon y barra lateral colapsada.
  * *Monocromo:* versión en plata sobre fondo oscuro o en azul noche sobre fondo claro.
  * *Regla básica:* mantener siempre un margen libre alrededor del emblema y no deformar sus proporciones.

---

## 2. UI Guidelines (Guía de estilo)

Interfaz en **modo oscuro con base gris carbón neutro**, inspirada en el estilo limpio y compacto de Visual Studio Code, usando los tonos del logotipo como identidad y acento.

### Paleta de colores

| Rol | Color | Código HEX | Uso principal |
| :--- | :--- | :---: | :--- |
| **Fondo principal** | Gris carbón oscuro | `#121417` | Fondo general de la aplicación. |
| **Tarjetas y paneles** | Gris carbón medio | `#181B20` | Widgets, menú lateral, cabecera y bloques de ajustes. |
| **Elementos elevados** | Gris grafito | `#1F242B` | Botones secundarios, menús desplegables y hover. |
| **Fondo de marca** | Azul noche | `#0F172A` | Contenedor del logotipo y elementos de identidad. |
| **Acento principal** | Oro pálido | `#D4B978` | Botones principales, pestaña activa y elementos destacados. |
| **Texto principal** | Blanco suave | `#E6EDF3` | Títulos, datos principales y contenido. |
| **Texto secundario** | Gris claro | `#9BA3AE` | Subtítulos, etiquetas y metadatos. |
| **Bordes** | Gris oscuro | `#2A3038` | Líneas divisorias y contornos de tarjetas e inputs. |
| **Correcto (OK)** | Verde | `#10B981` | Servidores online, barras de uptime y confirmaciones. |
| **Aviso** | Amarillo | `#F59E0B` | Alertas preventivas y latencia alta. |
| **Error** | Rojo | `#EF4444` | Fallos críticos, caídas y errores de formulario. |
| **Información** | Azul | `#3B82F6` | Avisos neutros y datos secundarios. |

### Tipografía

* **Fuente principal:** **Segoe UI** (con respaldo automático a la fuente estándar del sistema).
* **Jerarquía:**
  * **KPIs y cifras destacadas:** `28px` (negrita).
  * **Títulos de pantalla:** `20px` (negrita).
  * **Títulos de tarjetas y secciones:** `15px` (seminegrita).
  * **Texto general y menús:** `13px` (normal).
  * **Etiquetas y botones:** `12px` (medio).
  * **Notas, fechas y detalles:** `11px` (normal).

### Espaciados y bordes

Diseño compacto basado en múltiplos de **4 px**:
* **Espaciado pequeño (`4px` – `8px`):** separación entre iconos, etiquetas y filas de listas.
* **Espaciado medio (`12px` – `16px`):** separación entre widgets en la rejilla y relleno interior de las tarjetas.
* **Espaciado grande (`24px` – `32px`):** relleno de formularios centrados (Login) y pantallas de estado.
* **Bordes y esquinas:** contornos finos de `1px` sin sombras pesadas y esquinas suavemente redondeadas (`4px` en etiquetas, `6px` en botones/inputs y `8px` en tarjetas).

---

## 3. Diseño defensivo y patrones

Pantallas pensadas para guiar al usuario ante errores o tiempos de espera, evitando bloqueos y confusión.

### Error 404 (Página no encontrada)
* **Diseño (`error-404.html`):** tarjeta centrada con el código `404` en oro pálido, una barra de estado con el último bloque en rojo indicando el fallo, la ruta que falló y un mensaje directo.
* **Solución para el usuario:** incluye dos botones claros (**«Volver atrás»** e **«Ir al Dashboard»**) para salir del error en un clic.

### Error en formulario (Login)
* **Diseño (`login-error.html`):** los campos incorrectos (correo o contraseña) se marcan con borde y resplandor en rojo (`#EF4444`) acompañados de un texto explicativo justo debajo de cada campo.
* **Retroalimentación general:** debajo del botón de **Iniciar sesión** aparece un recuadro rojo con el error global y los intentos restantes antes del bloqueo temporal, manteniendo escrito el usuario para no obligar a rellenar todo de nuevo.

### Pantalla de carga
* **Diseño (`loading.html`):** combina un aviso superior con indicador giratorio y barra de progreso en oro pálido junto a una vista previa en bloques grises animados (*skeleton*) que replican la estructura real del dashboard.
* **Objetivo:** reducir la sensación de espera y evitar saltos visuales cuando terminan de cargarse las gráficas y datos.