# Auditor de cookies AEPD (Drupal / WordPress)

**Drupal (Klaro!) · WordPress (CookieYes, Complianz, Cookiebot, Borlabs Cookie, Real Cookie Banner, tarteaucitron.io)**

Skill para asistentes de IA (Claude, Claude Code, Cursor, Gemini, OpenCode, Antigravity…) que los convierte en un **auditor técnico de cookies** según la normativa española: artículo 22.2 de la LSSI-CE, RGPD y la Guía sobre el uso de las cookies de la AEPD.

Está pensada para webs en:

- **Drupal** con el módulo **Klaro!**
- **WordPress** con los gestores de consentimiento (CMP) más habituales: **CookieYes, Complianz, Cookiebot, Borlabs Cookie, Real Cookie Banner, tarteaucitron.io** u otros.

Los principios valen para cualquier CMP; la skill sabe cómo bloquea los scripts cada uno de estos y cuáles son sus puntos débiles. Si no sabes qué CMP usa una web, la identifica a partir del código fuente.

Su enfoque: **lo que demuestra el cumplimiento es el comportamiento del navegador**, no solo la configuración del banner. Por eso, además de revisar el código y la configuración, guía al usuario para comprobar con las herramientas de desarrollo qué cookies y peticiones aparecen antes y después de responder al banner.

> **Aviso:** esta skill ofrece una auditoría técnica y orientativa. No sustituye el asesoramiento jurídico.

---

## Qué revisa

1. **Bloqueo previo**: nada no exento (cookies, localStorage, píxeles, pings de Consent Mode «avanzado») antes de un consentimiento afirmativo.
2. **Scripts que el CMP no controla**: código inyectado por la CDN (Google tag gateway, Cloudflare Zaraz), scripts que se ejecutan antes del CMP, cargas duplicadas de GTM, iframes `noscript` y herramientas de terceros como CRM, email marketing o chats. En WordPress, además: plugins con analítica propia (Site Kit, MonsterInsights, píxeles de WooCommerce…), plugins de caché y optimización que rompen el bloqueo, y Google Consent Mode en modo avanzado.
3. **Simetría** entre «Aceptar» y «Rechazar» en la primera capa.
4. **Sin casillas premarcadas** en el panel granular.
5. **Información clara**: finalidades concretas, cookies propias o de terceros, sin «mejorar tu experiencia».
6. **Revocación permanente** desde la propia web (y que el enlace funcione de verdad).
7. **El scroll o la navegación no son consentimiento.**
8. **Política de cookies** con tabla completa y coherente con lo que se ve en el navegador.

El resultado es un informe `AUDITORIA_COOKIES.md` con el estado de cumplimiento, las evidencias, una matriz de deficiencias ordenada por gravedad, las correcciones concretas y cómo verificarlas.

---

## Instalación

El archivo de la skill es [`skills/auditor-cookies-aepd/SKILL.md`](skills/auditor-cookies-aepd/SKILL.md).

### Claude Code

Copia la carpeta `skills/auditor-cookies-aepd/` en:

- `.claude/skills/auditor-cookies-aepd/SKILL.md` dentro de tu proyecto, o
- `~/.claude/skills/auditor-cookies-aepd/SKILL.md` para tenerla en todos tus proyectos.

Claude Code la usará cuando le pidas auditar cookies o revisar la configuración del banner.

### Claude (web, escritorio)

Si tu plan permite añadir skills, comprime la carpeta `auditor-cookies-aepd` en un ZIP (con `SKILL.md` dentro) y súbela desde los ajustes de Claude. Si no, pega el contenido de `SKILL.md` al inicio de la conversación o en las instrucciones de un proyecto.

### Cursor

Crea `.cursor/rules/auditor-cookies-aepd.mdc` y pega dentro el contenido de `SKILL.md`.

### Otros asistentes (Gemini, OpenCode, Antigravity…)

Añade el contenido de `SKILL.md` al archivo de reglas o instrucciones que use tu herramienta. En un chat, pégalo al principio de la conversación.

---

## Prompts de ejemplo

### En un entorno de código (Claude Code, Cursor…)

**Auditoría completa del proyecto**
> Usa la skill de auditoría de cookies AEPD. Revisa este proyecto y genera un informe en `AUDITORIA_COOKIES.md`. Indícame también qué pruebas debo hacer en el navegador para confirmar el resultado.

**Drupal con Klaro!**
> Revisa la configuración exportada de Klaro (archivos `klaro.*.yml` en la carpeta de configuración), el módulo que carga Google Tag y las plantillas Twig. Comprueba que cada servicio no esencial tiene `default: false`, que tiene sus scripts asignados como fuentes y que el enlace de revocación del pie de página es correcto.

**WordPress (cualquier CMP)**
> Esta web WordPress usa [CookieYes / Complianz / Cookiebot / Borlabs / Real Cookie Banner / tarteaucitron]. Inspecciona `header.php`, `functions.php` y los plugins activos. Verifica que ningún script de Google Analytics, Meta Pixel u otra herramienta se carga sin pasar por el CMP, y revisa si los plugins de caché u optimización pueden estar rompiendo el bloqueo.

**Antes de añadir una herramienta nueva**
> Vamos a añadir Hotjar (o GTM, Brevo, un chat…). Dime cómo configurarlo en nuestro CMP para que no se cargue nada antes del consentimiento.

### En un chat (Claude, Gemini…)

**Auditoría con pruebas del navegador**
> Quiero auditar mi web [URL]. Guíame paso a paso para hacer la prueba en el navegador y dime qué capturas y qué código necesitas. Luego genera el informe.

**Código fuente y configuración**
> Te paso el código fuente de mi página (Ctrl+U) y la configuración del banner. Usa la skill de auditoría de cookies AEPD para revisarlos. Si no sabes qué gestor de cookies uso, identifícalo:
> [pegar aquí]

**Textos del banner**
> Evalúa estos textos de la primera y segunda capa según los criterios de la AEPD. Señala frases vagas o finalidades que no correspondan a lo que usa la web:
> [pegar aquí]

**Tabla de cookies**
> Revisa esta tabla de cookies de nuestra política. ¿Falta algún dato (identificador, proveedor, finalidad, duración) o alguna cookie que hayamos visto en el navegador?
> [pegar aquí]

---

## Cómo probar tu web (resumen)

1. Abre una ventana de incógnito **nueva** y borra los datos del sitio. Si la web tiene caché de página, púrgala tras cada cambio.
2. Prueba preferentemente en Chrome/Chromium: la protección antirrastreo de Firefox puede ocultar peticiones que otros visitantes sí harían.
3. Sin tocar el banner, revisa en DevTools las pestañas **Red/Network** y **Cookies**.
4. Repite tras «Aceptar» y, después de volver a limpiar, tras «Rechazar», cambiando también de página.

Lo esperado: antes de responder al banner y tras rechazar, ninguna cookie ni petición de analítica, marketing o terceros no esenciales.

---

## Referencias

- [Guía sobre el uso de las cookies (AEPD)](https://www.aepd.es/guias/guia-cookies.pdf)
- [Informes jurídicos de la AEPD (datos abiertos)](https://www.aepd.es/la-agencia/datos-abiertos)
- [¿Te pueden sancionar por tu política de cookies? (EspagnExport)](https://www.espagnexport.com/es/posibles-sanciones-politica-de-cookies)

---
**Aviso:** esta skill ofrece una auditoría técnica y orientativa. No sustituye el asesoramiento jurídico ni la consulta de la normativa vigente (LSSI-CE, RGPD) y de las guías e informes de la AEPD, que pueden actualizarse. Los resultados de una IA pueden contener errores: verifícalos siempre en el navegador y en las fuentes oficiales.

## Contribuir

Las mejoras son bienvenidas: abre una *issue* o un *pull request* con nuevos casos detectados, otros CMP o actualizaciones de criterio de la AEPD.

## Autor

Rafael Verde, [EspagnExport](https://www.espagnexport.com). Comercio exterior y marketing digital para mercados francófonos.
