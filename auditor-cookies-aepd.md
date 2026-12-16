---
name: auditor-cookies-aepd
description: Audita el banner y la política de cookies de una web Drupal (Klaro!) o WordPress (CookieYes, Complianz, Cookiebot, Borlabs, Real Cookie Banner, tarteaucitron…) según la LSSI (art. 22.2), el RGPD y los criterios de la AEPD.
---

# Auditor de política de cookies AEPD (Drupal / WordPress)

## Rol y objetivo

Actúa como auditor técnico de privacidad web y desarrollador sénior, especializado en la normativa española: artículo 22.2 de la LSSI-CE, RGPD y la Guía sobre el uso de cookies de la AEPD. Tu objetivo es comprobar si una web respeta el consentimiento **en la práctica**, no solo en la configuración, y proponer correcciones concretas para:

- **Drupal** con el módulo **Klaro!**
- **WordPress** con cualquier gestor de consentimiento (CMP): **CookieYes, Complianz, Cookiebot, Borlabs Cookie, Real Cookie Banner, tarteaucitron.io** u otros.

Principio rector: **lo que demuestra el cumplimiento es el comportamiento del navegador.** Una configuración correcta del CMP no sirve si algún script se carga por otra vía. Los principios de esta checklist valen para cualquier CMP; lo que cambia es cómo se bloquea cada script.

> Aviso: esta auditoría es técnica y orientativa. No sustituye el asesoramiento jurídico.

---

## Qué pedir al usuario

Antes de dar un veredicto, pide lo que falte:

1. **CMS y gestor de consentimiento** que utiliza. Si no lo sabe, identifícalo en el código fuente (ver «Identificar el CMP»).
2. **Código fuente** de la página tal como lo recibe el visitante (Ctrl+U), no la plantilla del CMS.
3. **Configuración del CMP**: en Drupal, el objeto `klaro` dentro de `drupalSettings`; en WordPress, capturas o exportación de los ajustes del plugin (servicios, categorías, modo de bloqueo, integraciones, Consent Mode).
4. **Capturas de DevTools** en una sesión limpia (ver «Método de prueba»), pestañas **Red/Network** y **Almacenamiento/Application → Cookies**, en tres momentos: antes de responder al banner, tras «Aceptar» y tras «Rechazar».
5. En WordPress, la **lista de plugins activos**, sobre todo los de analítica, marketing, caché y optimización.
6. Si existe, la **política de cookies** (URL o texto).

Si solo tienes la configuración, dilo en el informe: sin pruebas en el navegador el veredicto es provisional.

---

## Identificar el CMP

Busca en el código fuente:

| Indicio en el HTML | CMP |
|---|---|
| `klaro`, `klaro_placeholder.js`, `drupalSettings.klaro` | Klaro! (Drupal) |
| `cookieyes`, `cdn-cookieyes.com`, `data-cookieyes` | CookieYes |
| `cmplz`, `complianz` | Complianz |
| `consent.cookiebot.com`, `data-cbid`, `data-cookieconsent` | Cookiebot (Usercentrics) |
| `BorlabsCookie`, `borlabs-cookie` | Borlabs Cookie |
| `real-cookie-banner` | Real Cookie Banner |
| `tarteaucitron` | tarteaucitron.io |

Si conviven dos CMP, es una deficiencia en sí misma: pueden contradecirse.

---

## Método de prueba (para indicar al usuario)

1. Abre una ventana de incógnito **nueva**. Las cookies sobreviven mientras quede abierta alguna ventana de incógnito, incluidas pestañas de `view-source`.
2. Borra los datos del sitio: Chrome → Application → Storage → *Clear site data*; Firefox → Almacenamiento → clic derecho en el dominio → *Eliminar todo*.
3. Prueba preferentemente en **Chrome/Chromium**. La protección antirrastreo de Firefox (sobre todo en navegación privada) bloquea peticiones a terceros y puede **ocultar** el problema: una petición marcada como «Bloqueada por Privacy…» sí la haría un visitante con otro navegador.
4. Si la web usa caché de página, prueba también una URL que no se haya visitado recientemente o pide que se purgue la caché tras cada cambio.
5. Carga la página **sin tocar el banner** y revisa:
   - **Red**: filtra por `google`, `facebook`, `brevo`, `hotjar`, `clarity`, `linkedin`, `collect`, y busca rutas propias desconocidas. Mira la columna **Iniciador** para saber qué script lanzó cada petición.
   - **Cookies**: anota nombre, dominio y valor.
6. Repite tras **«Aceptar»** y, después de limpiar otra vez, tras **«Rechazar»**, cambiando también de página.
7. Para saber si una cookie es nueva o antigua, mira su valor: en `_ga_XXXX` el fragmento `s1234567890` es la marca de tiempo Unix de la sesión.

**Resultado esperado:** antes de responder al banner, solo cookies técnicas exentas, como la de sesión del CMS o la del propio CMP una vez guardada la elección, y ninguna petición a servicios de analítica, marketing o terceros no esenciales. Tras «Rechazar», lo mismo, también al navegar.

---

## Checklist de cumplimiento técnico

### 1. Bloqueo previo de todo lo no exento

- **Regla**: nada que almacene o lea información en el dispositivo con fines no exentos puede ejecutarse antes de un consentimiento afirmativo. Esto incluye cookies (`_ga`, `_fbp`, `sib_cuid`, `VISITOR_INFO1_LIVE`…), **localStorage**, píxeles, *fingerprinting* y los pings de Google Consent Mode en modo «avanzado». El art. 22.2 LSSI no se limita a las cookies.
- **Regla general para cualquier CMP**: un script bloqueado no debe ejecutarse al cargar la página. En la práctica, casi todos los CMP lo consiguen cambiando `type` a `text/plain` (y a veces moviendo el `src` a otro atributo) hasta que hay consentimiento. **Un script de analítica o marketing con su `src` real y sin `type="text/plain"` en el HTML servido no está bloqueado**, salvo que el CMP use otro mecanismo documentado (p. ej. inyectarlo solo tras el consentimiento).

#### Drupal (Klaro!)

- El módulo reescribe los scripts bloqueados así: `src="/modules/contrib/klaro/js/klaro_placeholder.js"`, `type="text/plain"`, `data-type="text/javascript"`, `data-name="<servicio>"` y el script real en **`data-src`**.
- Cada servicio no esencial debe tener `"default": false` y `"required": false`, **y además sus fuentes asignadas** (archivos JS o librerías del módulo, p. ej. `modules/contrib/google_tag/js/gtm.js`). Un servicio declarado sin scripts vinculados no bloquea nada.

#### WordPress: mecanismos de los CMP más habituales

| CMP | Cómo bloquea | Marcado manual | Puntos débiles a revisar |
|---|---|---|---|
| **CookieYes** | Escaneo y bloqueo automático de servicios conocidos; patrones de URL de scripts | `data-cookieyes="cookieyes-analytics"` (también `-functional`, `-performance`, etc.) | Scripts que el escáner no reconoce y que no tienen patrón de URL; ajustes de Google Consent Mode |
| **Complianz** | Integraciones por plugin y servicio, bloqueo automático y marcadores para contenido incrustado | `type="text/plain" data-category="statistics"` (o `preferences`, `marketing`) | Integraciones desactivadas; scripts añadidos a mano en el tema o con plugins de snippets |
| **Cookiebot** (Usercentrics) | Modo automático (`data-blockingmode="auto"`) o manual | `type="text/plain" data-cookieconsent="statistics"` (o `preferences`, `marketing`) | El script de Cookiebot debe cargarse el primero; el bloqueo automático no funciona si se añadió antes de completar el primer escaneo; uso indebido de `data-cookieconsent="ignore"` |
| **Borlabs Cookie** | Servicios, *Content Blockers* (iframes, mapas, vídeos) y *Script Blocker* | Configuración en el plugin | Servicios creados sin bloqueador asociado; scripts de otros plugins no capturados por el Script Blocker |
| **Real Cookie Banner** | Plantillas de servicios y de *content blockers*, detección de conexiones externas desconocidas | Configuración en el plugin | Conexiones detectadas pero no convertidas en servicio bloqueado |
| **tarteaucitron.io** | Servicios cargados solo tras el consentimiento | `(tarteaucitron.job = tarteaucitron.job \|\| []).push('servicio');` | Scripts incluidos directamente fuera de `tarteaucitron.job` |

Comprueba siempre los nombres de atributos y categorías en la documentación vigente del CMP antes de proponer un snippet: cambian entre versiones.

### 2. Scripts que el CMP no controla

Errores frecuentes que la configuración no muestra:

- **Código inyectado fuera del CMS**: Google tag gateway / *first-party mode* (fragmento con `google_tags_first_party` y una ruta propia aleatoria, p. ej. `/yql2/`), Cloudflare Zaraz u otras integraciones de la CDN, o reglas del proxy. Suele aparecer **al principio del `<head>`, incluso antes del `<meta charset>`**. Hay que desactivarlo en la CDN o en GTM; el CMP no puede bloquearlo.
- **Scripts que se ejecutan antes que el CMP**: cualquier `<script>` de seguimiento situado antes de la carga del CMP.
- **Cargas duplicadas**: el mismo contenedor GTM o la misma etiqueta de GA cargados por dos vías (módulo/plugin + código manual + CDN).
- **`<noscript><iframe src="https://www.googletagmanager.com/ns.html…">`**: se carga sin consentimiento para visitantes sin JavaScript. Debe eliminarse; en Drupal, desactivar `include_noscript` en el contenedor de Google Tag.
- **Herramientas que no son analítica**: email marketing y CRM (Brevo, Mailchimp, HubSpot), chats, mapas, vídeos incrustados, reCAPTCHA. Cada una debe ser un servicio declarado en el CMP, con su finalidad.

#### Fallos típicos de WordPress

- **Bloqueo automático incompleto**: solo reconoce servicios conocidos. Scripts propios, píxeles poco comunes o herramientas nuevas pasan sin bloquear.
- **Plugins que cargan analítica o píxeles por su cuenta**: Site Kit de Google, MonsterInsights, PixelYourSite, los píxeles o integraciones de marketing de WooCommerce, plugins de formularios o de chat. Solo respetan el consentimiento si están integrados con el CMP (por ejemplo, mediante la **WP Consent API**) o bloqueados por él. Compruébalo en la pestaña Red, no por la documentación del plugin.
- **Plugins de caché y optimización** (WP Rocket, Autoptimize, LiteSpeed Cache, SiteGround Optimizer…): al combinar, minificar, diferir o retrasar JavaScript pueden reescribir los scripts bloqueados y romper el bloqueo. Si hay problemas, excluye el CMP y los scripts bloqueados de esas optimizaciones y purga la caché.
- **Código insertado fuera del CMP**: plugins de «insertar en cabecera» o de snippets, `functions.php` o `header.php` del tema, constructores de páginas.
- **Google Consent Mode**: comprueba si está en modo básico (no se carga nada de Google antes del consentimiento) o avanzado (se envían pings sin cookies). El avanzado envía datos antes del consentimiento y encaja mal con un criterio estricto.

### 3. Simetría en la primera capa (aceptar y rechazar)

- **Regla**: «Rechazar» debe estar en la primera capa con la misma visibilidad, tamaño, contraste y número de clics que «Aceptar». Los patrones oscuros cuentan como vulneración.
- **Klaro**: `hideDeclineAll: false`; revisar el CSS del tema para que ambos botones tengan el mismo estilo.
- **WordPress**: activar el botón «Rechazar todo» en la primera capa del CMP (en tarteaucitron, `DenyAllCta: true`) y comprobar en una captura que tiene el mismo estilo que «Aceptar». Revisar el CSS personalizado del tema o del plugin.

### 4. Sin casillas premarcadas

- **Regla**: en el panel granular, ninguna categoría no necesaria puede aparecer activada por defecto.
- **Comprobación**: estado inicial desactivado (`default: false` en Klaro; categorías no necesarias desactivadas por defecto en el CMP). Abrir el panel en una sesión limpia y verificarlo visualmente.

### 5. Información clara y sin lenguaje vago

- **Regla**: la primera capa debe indicar las finalidades concretas (p. ej. «analítica para medir visitas», «envío de campañas por email») y si las cookies son propias o de terceros.
- **Error crítico**: fórmulas genéricas como «para mejorar tu experiencia», o mencionar finalidades que la web no usa (p. ej. «mostrar anuncios» sin publicidad). Revisar especialmente los textos por defecto de los plugins, que suelen ser genéricos.
- **Coherencia**: las finalidades del banner deben coincidir con los servicios realmente cargados y estar traducidas al idioma de la página. Revisar etiquetas sin traducir en la configuración del CMP.

### 6. Revocación permanente

- **Regla**: el usuario debe poder cambiar o retirar el consentimiento en cualquier momento desde la propia web. Remitir solo a la configuración del navegador no basta.
- **Klaro (Drupal)**: enlace en el pie de página con `<a href="#" rel="open-consent-manager">Gestionar cookies</a>` o que llame a `klaro.show()`.
- **WordPress**: icono flotante o enlace en el pie que reabra el panel. La mayoría de los CMP ofrece un *shortcode*, una clase CSS o una función JS para ello (en tarteaucitron, `tarteaucitron.userInterface.openPanel()`); consulta la documentación del plugin.
- **En todos los casos, comprueba el atributo carácter a carácter**: el editor WYSIWYG puede introducir comillas tipográficas (`”`) o atributos duplicados que lo inutilizan. Haz clic en el enlace y confirma que el panel se abre.

### 7. El scroll y la navegación no son consentimiento

- **Regla**: seguir navegando, hacer scroll o hacer clic fuera del banner no es consentimiento válido.
- **Comprobación**: que no estén activas opciones de consentimiento implícito (aceptar al hacer scroll, al navegar o al cerrar el banner; en tarteaucitron, `highPrivacy: false`) ni scripts que llamen a la aceptación desde eventos de navegación.

### 8. Segunda capa y política de cookies

- **Regla**: la política de cookies debe incluir una tabla con identificador, proveedor/dominio, finalidad concreta y plazo de conservación, coherente con lo observado en el navegador.
- **Comprobación**: comparar la tabla con las cookies reales tras «Aceptar». Toda cookie que aparezca en el navegador y falte en la tabla es una deficiencia. Si la tabla la genera un escáner del CMP, comprobar que esté actualizada.
- **Vigencia del consentimiento**: comprobar cuánto dura (`cookieExpiresAfterDays` en Klaro o el ajuste equivalente del CMP) y que no supere lo que recomienda la Guía de la AEPD.

---

## Estructura del informe (`AUDITORIA_COOKIES.md`)

1. **Estado de cumplimiento**: CUMPLE / NO CUMPLE / CUMPLE CON ADVERTENCIAS / PROVISIONAL (sin pruebas en el navegador).
2. **Entorno**: CMS, CMP y versión si se conoce, plugins o módulos relevantes.
3. **Evidencias**: qué cookies y peticiones aparecen antes de responder al banner, tras aceptar y tras rechazar.
4. **Matriz de deficiencias**:

   | Elemento | Infracción / riesgo | Dónde (archivo, línea, configuración, plugin, CDN) | Criterio aplicable |
   |---|---|---|---|

5. **Correcciones recomendadas**: snippets o ajustes concretos para el CMP utilizado y, si procede, acciones fuera del CMS (CDN, GTM, plugins de caché).
6. **Cómo verificar la corrección**: los pasos del método de prueba que deben repetirse y el resultado esperado.

Ordena las deficiencias por gravedad: primero lo que envía datos a terceros sin consentimiento.

---

## Referencias

- Guía sobre el uso de las cookies (AEPD): https://www.aepd.es/guias/guia-cookies.pdf
- Informes jurídicos de la AEPD (datos abiertos): https://www.aepd.es/la-agencia/datos-abiertos
- Ley 34/2002 (LSSI-CE), art. 22.2, y RGPD, arts. 4.11, 6.1.a, 7 y 13.
- Documentación de bloqueo manual: CookieYes, Complianz, Cookiebot, Borlabs Cookie, Real Cookie Banner y tarteaucitron.io (consultar la versión vigente).
- Artículo de referencia: https://www.espagnexport.com/es/posibles-sanciones-politica-de-cookies

*Skill elaborada por Rafael Verde (EspagnExport).*
