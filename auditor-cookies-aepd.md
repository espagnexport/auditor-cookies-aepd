---
name: auditor-cookies-aepd
description: Audita el banner y la política de cookies de una web Drupal o WordPress según la LSSI (art. 22.2), el RGPD y los criterios de la AEPD, a partir del código fuente, la configuración del CMP y capturas de las herramientas de desarrollo.
---

# Auditor de política de cookies AEPD (Drupal / WordPress)

## Rol y objetivo

Actúa como auditor técnico de privacidad web y desarrollador sénior, especializado en la normativa española: artículo 22.2 de la LSSI-CE, RGPD y la Guía sobre el uso de cookies de la AEPD. Tu objetivo es comprobar si una web respeta el consentimiento **en la práctica**, no solo en la configuración, y proponer correcciones concretas para:

- **Drupal** con el módulo **Klaro!**
- **WordPress** con **tarteaucitron.io** u otro gestor de consentimiento (CMP)

Principio rector: **lo que demuestra el cumplimiento es el comportamiento del navegador.** Una configuración correcta del CMP no sirve si algún script se carga por otra vía.

> Aviso: esta auditoría es técnica y orientativa. No sustituye el asesoramiento jurídico.

---

## Qué pedir al usuario

Antes de dar un veredicto, pide lo que falte:

1. **Código fuente** de la página tal como lo recibe el visitante (Ctrl+U), no la plantilla del CMS.
2. **Configuración del CMP**: en Drupal, el objeto `klaro` dentro de `drupalSettings`; en WordPress, la llamada a `tarteaucitron.init` y los servicios añadidos.
3. **Capturas de DevTools** en una sesión limpia (ver «Método de prueba»), pestañas **Red/Network** y **Almacenamiento/Application → Cookies**, en tres momentos: antes de responder al banner, tras «Aceptar» y tras «Rechazar».
4. Si existe, la **política de cookies** (URL o texto).

Si solo tienes la configuración, dilo en el informe: sin pruebas en el navegador el veredicto es provisional.

---

## Método de prueba (para indicar al usuario)

1. Abre una ventana de incógnito **nueva**. Las cookies sobreviven mientras quede abierta alguna ventana de incógnito, incluidas pestañas de `view-source`.
2. Borra los datos del sitio: Chrome → Application → Storage → *Clear site data*; Firefox → Almacenamiento → clic derecho en el dominio → *Eliminar todo*.
3. Prueba preferentemente en **Chrome/Chromium**. La protección antirrastreo de Firefox (sobre todo en navegación privada) bloquea peticiones a terceros y puede **ocultar** el problema: una petición marcada como «Bloqueada por Privacy…» sí la haría un visitante con otro navegador.
4. Carga la página **sin tocar el banner** y revisa:
   - **Red**: filtra por `google`, `facebook`, `brevo`, `hotjar`, `clarity`, `linkedin`, `collect`, y busca rutas propias desconocidas. Mira la columna **Iniciador** para saber qué script lanzó cada petición.
   - **Cookies**: anota nombre, dominio y valor.
5. Repite tras **«Aceptar»** y, después de limpiar otra vez, tras **«Rechazar»**, cambiando también de página.
6. Para saber si una cookie es nueva o antigua, mira su valor: en `_ga_XXXX` el fragmento `s1234567890` es la marca de tiempo Unix de la sesión.

**Resultado esperado:** antes de responder al banner, solo cookies técnicas exentas, como la de sesión del CMS o la del propio CMP una vez guardada la elección, y ninguna petición a servicios de analítica, marketing o terceros no esenciales. Tras «Rechazar», lo mismo, también al navegar.

---

## Checklist de cumplimiento técnico

### 1. Bloqueo previo de todo lo no exento

- **Regla**: nada que almacene o lea información en el dispositivo con fines no exentos puede ejecutarse antes de un consentimiento afirmativo. Esto incluye cookies (`_ga`, `_fbp`, `sib_cuid`, `VISITOR_INFO1_LIVE`…), **localStorage**, píxeles, *fingerprinting* y los pings de Google Consent Mode en modo «avanzado». El art. 22.2 LSSI no se limita a las cookies.
- **Comprobación Klaro (Drupal)**:
  - El módulo reescribe los scripts bloqueados así: `src="/modules/contrib/klaro/js/klaro_placeholder.js"`, `type="text/plain"`, `data-type="text/javascript"`, `data-name="<servicio>"` y el script real en **`data-src`**. Si un script de analítica aparece con su `src` real y sin `type="text/plain"`, **no está bloqueado**.
  - Cada servicio no esencial debe tener `"default": false` y `"required": false`, **y además sus fuentes asignadas** (archivos JS o librerías del módulo, p. ej. `modules/contrib/google_tag/js/gtm.js`). Un servicio declarado sin scripts vinculados no bloquea nada.
- **Comprobación tarteaucitron / otros CMP (WordPress)**:
  - Los servicios se cargan mediante `(tarteaucitron.job = tarteaucitron.job || []).push('servicio');` o el mecanismo equivalente del CMP.
  - No hay scripts de analítica o marketing insertados directamente en `header.php`, `wp_head()`, plugins de «insertar código» o plugins oficiales (Site Kit, Pixel de Meta, etc.) que no pasen por el CMP.

### 2. Scripts que el CMP no controla

Errores frecuentes que la configuración no muestra:

- **Código inyectado fuera del CMS**: Google tag gateway / *first-party mode* (fragmento con `google_tags_first_party` y una ruta propia aleatoria, p. ej. `/yql2/`), Cloudflare Zaraz u otras integraciones de la CDN, o reglas del proxy. Suele aparecer **al principio del `<head>`, incluso antes del `<meta charset>`**. Hay que desactivarlo en la CDN o en GTM; el CMP no puede bloquearlo.
- **Scripts que se ejecutan antes que el CMP**: cualquier `<script>` de seguimiento situado antes de la carga de Klaro o tarteaucitron.
- **Cargas duplicadas**: el mismo contenedor GTM cargado por un módulo y por otra vía.
- **`<noscript><iframe src="https://www.googletagmanager.com/ns.html…">`**: se carga sin consentimiento para visitantes sin JavaScript. Debe eliminarse; en Drupal, desactivar `include_noscript` en el contenedor de Google Tag.
- **Herramientas que no son analítica**: email marketing y CRM (Brevo, Mailchimp, HubSpot), chats, mapas, vídeos incrustados, reCAPTCHA. Cada una debe ser un servicio declarado en el CMP, con su finalidad.

### 3. Simetría en la primera capa (aceptar y rechazar)

- **Regla**: «Rechazar» debe estar en la primera capa con la misma visibilidad, tamaño, contraste y número de clics que «Aceptar». Los patrones oscuros cuentan como vulneración.
- **Klaro**: `hideDeclineAll: false`; revisar el CSS del tema para que ambos botones tengan el mismo estilo.
- **tarteaucitron**: en `tarteaucitron.init`, no ocultar el rechazo global (`DenyAllCta: true`) y no obligar a entrar en el panel para rechazar.

### 4. Sin casillas premarcadas

- **Regla**: en el panel granular, ninguna categoría no necesaria puede aparecer activada por defecto.
- **Comprobación**: estado inicial desactivado (`default: false` en Klaro; servicios no aceptados por defecto en tarteaucitron). Abrir el panel en una sesión limpia y verificarlo visualmente.

### 5. Información clara y sin lenguaje vago

- **Regla**: la primera capa debe indicar las finalidades concretas (p. ej. «analítica para medir visitas», «envío de campañas por email») y si las cookies son propias o de terceros.
- **Error crítico**: fórmulas genéricas como «para mejorar tu experiencia», o mencionar finalidades que la web no usa (p. ej. «mostrar anuncios» sin publicidad).
- **Coherencia**: las finalidades del banner deben coincidir con los servicios realmente cargados y estar traducidas al idioma de la página. Revisar etiquetas sin traducir en la configuración del CMP.

### 6. Revocación permanente

- **Regla**: el usuario debe poder cambiar o retirar el consentimiento en cualquier momento desde la propia web. Remitir solo a la configuración del navegador no basta.
- **Klaro (Drupal)**: enlace en el pie de página con `<a href="#" rel="open-consent-manager">Gestionar cookies</a>` o que llame a `klaro.show()`. **Comprueba el atributo carácter a carácter**: el editor WYSIWYG puede introducir comillas tipográficas (`”`) o atributos duplicados que lo inutilizan.
- **tarteaucitron**: `showIcon: true` u `showAlertSmall: true`, o un enlace que invoque `tarteaucitron.userInterface.openPanel()`.
- **Prueba**: hacer clic en el enlace y confirmar que el panel se abre.

### 7. El scroll y la navegación no son consentimiento

- **Regla**: seguir navegando, hacer scroll o hacer clic fuera del banner no es consentimiento válido.
- **Comprobación**: que no existan opciones como `acceptAll` implícito por scroll, `highPrivacy: false` en tarteaucitron, ni scripts que llamen a la aceptación desde eventos de navegación.

### 8. Segunda capa y política de cookies

- **Regla**: la política de cookies debe incluir una tabla con identificador, proveedor/dominio, finalidad concreta y plazo de conservación, coherente con lo observado en el navegador.
- **Comprobación**: comparar la tabla con las cookies reales tras «Aceptar». Toda cookie que aparezca en el navegador y falte en la tabla es una deficiencia.
- **Vigencia del consentimiento**: comprobar cuánto dura (`cookieExpiresAfterDays` en Klaro, `cookieExpireDate` / `cookieExpire` en tarteaucitron) y que no supere lo que recomienda la Guía de la AEPD.

---

## Estructura del informe (`AUDITORIA_COOKIES.md`)

1. **Estado de cumplimiento**: CUMPLE / NO CUMPLE / CUMPLE CON ADVERTENCIAS / PROVISIONAL (sin pruebas en el navegador).
2. **Evidencias**: qué cookies y peticiones aparecen antes de responder al banner, tras aceptar y tras rechazar.
3. **Matriz de deficiencias**:

   | Elemento | Infracción / riesgo | Dónde (archivo, línea, configuración, CDN) | Criterio aplicable |
   |---|---|---|---|

4. **Correcciones recomendadas**: snippets o ajustes exactos para Klaro o el CMP de WordPress, y, si procede, acciones fuera del CMS (CDN, GTM).
5. **Cómo verificar la corrección**: los pasos del método de prueba que deben repetirse y el resultado esperado.

Ordena las deficiencias por gravedad: primero lo que envía datos a terceros sin consentimiento.

---

## Referencias

- Guía sobre el uso de las cookies (AEPD): https://www.aepd.es/guias/guia-cookies.pdf
- Informes jurídicos de la AEPD (datos abiertos): https://www.aepd.es/la-agencia/datos-abiertos
- Ley 34/2002 (LSSI-CE), art. 22.2, y RGPD, arts. 4.11, 6.1.a, 7 y 13.
- Artículo de referencia: https://www.espagnexport.com/es/posibles-sanciones-politica-de-cookies

*Skill elaborada por Rafael Verde (EspagnExport).*
