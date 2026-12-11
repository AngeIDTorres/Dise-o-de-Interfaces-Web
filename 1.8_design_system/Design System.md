# Design System & Strategy — Tarly

---

## 1. Branding y logotipo

### Concepto de marca
**Tarly** toma su nombre y estética del estornino (*starling*), un ave pequeña capaz de coordinar vuelos complejos en bandada con gasto mínimo de energía. Esa metáfora refleja la arquitectura del producto: un núcleo central ligero que coordina múltiples agentes distribuidos en tiempo real sin sobrecarga (*cero bloatware*).

### Personalidad de marca (atributos del *starling*)
| Atributo | Relación con el ave | Aplicación en Tarly |
| :--- | :--- | :--- |
| **Ligero** | Vuelo rápido y bajo peso corporal. | Interfaz limpia, carga < 2 s y agentes con consumo mínimo de CPU/RAM. |
| **Ágil** | Cambios de dirección instantáneos. | Flujos directos, edición *drag & drop* sin código y respuesta en vivo vía WebSockets. |
| **Sincronizado** | Murmuraciones coordinadas de miles de ejemplares. | Monitorización unificada y dashboards multihost en tiempo real. |
| **Adaptable** | Capaz de prosperar en entornos muy distintos. | Despliegue *self-hosted* multiplataforma (Linux/Windows) y plantillas JSON comunitarias. |

### Tono de voz en la interfaz
* **Técnico y directo:** etiquetas claras orientadas a *SysAdmins* y equipos IT, evitando jerga innecesaria o textos decorativos largos.
* **Transparente:** los errores, estados de conexión y métricas muestran siempre causa y acción disponible sin ocultar información crítica.

### Logotipo y normas de uso
El emblema representa la silueta estilizada de un estornino en vuelo con trazos geométricos y filigranas de estética élfica, limitado a **3 colores**:
* **Azul noche (`#0F172A`):** cuerpo y contorno principal (estabilidad y control).
* **Plata (`#CBD5E1`):** brillos y detalles del plumaje (claridad técnica).
* **Oro pálido (`#D4B978`):** puntos luminosos del cuerpo y estrellas (precisión y acento de marca).

**Versiones del logotipo**
* **Imagotipo principal:** emblema completo + palabra `TARLY`. Uso en pantalla de Login, documentación y portada web.
* **Isotipo reducido:** silueta simplificada del estornino sin filigranas externas ni texto. Uso en *favicon* (`16×16` / `32×32 px`) y cabecera de *sidebar* colapsado.
* **Monocromo:** versión en plata (`#E2E8F0`) sobre fondos oscuros y en azul noche (`#0F172A`) sobre fondos claros o impresos.

**Reglas básicas**
* **Área de respeto:** margen libre mínimo equivalente al 25 % de la altura del emblema en sus cuatro lados.
* **Tamaño mínimo:** `28 px` de altura para el isotipo; `64 px` para el imagotipo completo.
* **Usos no permitidos:** deformar proporciones, aplicar sombras difusas o degradados ajenos a la paleta, ni colocar el emblema oscuro sin contraste sobre fondos negros.

---

## 2. UI Guidelines (Guía de estilo)

El diseño parte de un **tema oscuro en gris carbón neutro** (inspirado en paneles de observabilidad modernos y el ritmo compacto de Visual Studio Code), integrando los colores del logotipo como tono de identidad y acento principal.

### 2.1. Paleta de colores

#### Fondos y superficies (Gris carbón neutro + identidad del logo)
| Token CSS | HEX | Uso |
| :--- | :--- | :--- |
| `--bg-canvas` | `#121417` | Fondo base de la aplicación y lienzo del dashboard. |
| `--bg-surface` | `#181B20` | Tarjetas de widgets, sidebar, header y paneles de ajustes. |
| `--bg-elevated` | `#1F242B` | Modales, desplegables, inputs activos y *hover* de filas. |
| `--bg-brand-night` | `#0F172A` | Fondo de contenedores de marca (cabecera de identidad, badges destacados). |

#### Acentos de marca (derivados del logotipo)
| Token CSS | HEX / RGBA | Uso |
| :--- | :--- | :--- |
| `--accent-primary` | `#D4B978` | Botones primarios, elemento activo en navegación, foco y métricas destacadas. |
| `--accent-primary-hover` | `#E2CA8F` | Estado *hover* de botones y enlaces principales. |
| `--accent-primary-soft` | `rgba(212, 185, 120, 0.14)` | Fondo translúcido de pestañas activas y etiquetas de marca. |
| `--accent-silver` | `#CBD5E1` | Iconografía secundaria, bordes destacados y acentos neutros. |

#### Tipografía y bordes
| Token CSS | HEX | Uso |
| :--- | :--- | :--- |
| `--text-primary` | `#E6EDF3` | Títulos, valores KPI y texto principal (contraste > 12:1 sobre `#181B20`). |
| `--text-secondary` | `#9BA3AE` | Subtítulos, etiquetas de formulario y encabezados de tabla. |
| `--text-muted` | `#6B7280` | Metadatos, *timestamps*, *placeholders* y texto deshabilitado. |
| `--border-default` | `#2A3038` | Bordes finos (`1px`) de tarjetas, inputs y separadores. |
| `--border-subtle` | `#20252C` | Divisiones internas de tablas y rejillas de gráficas. |

#### Colores semánticos (telemetría y estados)
| Token CSS | HEX | Fondo suave (`14%`) | Uso |
| :--- | :--- | :--- | :--- |
| `--status-ok` | `#10B981` | `rgba(16, 185, 129, 0.14)` | Host/servicio online, barra *uptime* 100 %, validación correcta. |
| `--status-warn` | `#F59E0B` | `rgba(245, 158, 11, 0.14)` | Latencia alta, disco > 80 %, avisos preventivos. |
| `--status-error` | `#EF4444` | `rgba(239, 68, 68, 0.14)` | Host caído, errores de formulario, alertas críticas, 404. |
| `--status-info` | `#3B82F6` | `rgba(59, 130, 246, 0.14)` | Información de sistema, eventos informativos y series secundarias. |

---

### 2.2. Tipografía

* **Familia principal:** `Segoe UI`, con *fallback* del sistema (`'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, sans-serif`).
* **Cifras tabulares:** todas las métricas, porcentajes, latencias y tablas aplican `font-variant-numeric: tabular-nums` para evitar saltos horizontales al actualizarse por WebSocket.

| Nivel | Tamaño | Peso | Interlineado | Uso |
| :--- | :---: | :---: | :---: | :--- |
| **Display / KPI** | `28px` | `600` | `1.15` | Valores numéricos principales en tarjetas KPI y códigos (ej. `404`). |
| **H1 (Vista)** | `20px` | `600` | `1.3` | Título de pantalla (*Dashboard*, *Ajustes*, *Iniciar sesión*). |
| **H2 (Sección)** | `15px` | `600` | `1.35` | Cabeceras de paneles y títulos de widgets. |
| **Body (Base)** | `13px` | `400` | `1.5` | Texto general, filas de tablas, etiquetas de menú y descripciones. |
| **Label / UI** | `12px` | `500` | `1.4` | Etiquetas de inputs, *badges* de estado y botones compactos. |
| **Caption / Meta** | `11px` | `400` | `1.35` | *Timestamps*, ayudas de campo y ejes de gráficas. |

---

### 2.3. Espaciado, bordes y retícula (referencia VS Code)

Sistema basado en múltiplos de **`4px`** con densidad compacta orientada a herramientas técnicas:

| Token | Valor | Aplicación |
| :--- | :---: | :--- |
| `--space-1` | `4px` | Separación entre icono y etiqueta, *gap* entre barras de *uptime*. |
| `--space-2` | `8px` | Separación interna entre controles, *padding* vertical de inputs y filas. |
| `--space-3` | `12px` | *Gap* entre widgets en la rejilla, *padding* horizontal de botones e inputs. |
| `--space-4` | `16px` | *Padding* interno estándar de tarjetas/widgets y separación entre secciones. |
| `--space-6` | `24px` | *Padding* de modales, tarjeta de Login y vistas centradas. |
| `--space-8` | `32px` | Márgenes de pantallas de estado (404 y carga inicial). |

* **Bordes:** trazos limpios de `1px solid var(--border-default)` (sin sombras pesadas; la jerarquía se define por contraste de superficie y borde).
* **Radios de esquina:**
  * `4px`: *badges*, píldoras de barra *uptime* y elementos de menú lateral.
  * `6px`: botones, inputs y alertas en línea.
  * `8px`: tarjetas de widgets, paneles de configuración y modales.
* **Retícula del Dashboard:** 12 columnas dinámicas (*Gridstack.js*) con `gap: 12px` y *sidebar* fijo de `220px` (colapsable a `56px`).

---

## 3. Diseño defensivo y patrones

El diseño defensivo aplica los principios de **consistencia, simplicidad, visibilidad y retroalimentación** para que el usuario siempre entienda qué ocurre y cómo recuperarse ante un fallo o espera.

### 3.1. Error 404 (Página no encontrada)
* **Cuándo aparece:** al acceder a una URL inexistente, un dashboard eliminado o un host cuya referencia ya no está disponible.
* **Patrón visual:** tarjeta centrada sobre `--bg-canvas` con el isotipo de Tarly atenuado, código `404` en color `--accent-primary` (`#D4B978`), barra de estado con el último segmento en rojo semántico (`#EF4444`), título directo y descripción de una línea.
* **Recuperación:** botón primario **«Volver al Dashboard»** y acción secundaria **«Ir atrás»** para evitar callejones sin salida.

### 3.2. Validación y errores en formulario (Login)
* **Cuándo aparece:** formato de correo/usuario inválido, campo obligatorio vacío, contraseña incorrecta o bloqueo temporal por *rate limiting*.
* **Patrón visual:**
  * Campo afectado con borde `1px solid #EF4444` y halo de foco `0 0 0 3px rgba(239, 68, 68, 0.18)`.
  * Mensaje de ayuda inmediatamente debajo del campo con icono de alerta y causa concreta (nunca solo un cambio de color, garantizando accesibilidad).
  * Bloque de error general debajo del botón **Iniciar sesión** (con fondo `rgba(239, 68, 68, 0.12)` y borde rojo) cuando fallan las credenciales o se activa el *rate limiting*, indicando intentos restantes o tiempo de espera.
* **Prevención:** se conserva el usuario/correo introducido tras un error de contraseña y se evita limpiar todo el formulario.

### 3.3. Pantalla de carga (Inicial y Skeleton)
* **Cuándo aparece:** al arrancar la aplicación web, validar sesión OIDC o esperar la primera carga de métricas y widgets de la API.
* **Patrón visual:**
  * **Carga global:** vista centrada con el emblema de Tarly, barra de progreso indeterminada en oro pálido (`#D4B978`) y texto de estado breve (*«Conectando con el servidor de telemetría...»*).
  * **Skeleton de Dashboard:** réplica estructural de las tarjetas KPI, barra de *uptime* y gráfica en gris carbón con animación *shimmer* sutil (`#1F242B` → `#262C35`) para mantener el flujo estable sin saltos de maquetación (*CLS*).