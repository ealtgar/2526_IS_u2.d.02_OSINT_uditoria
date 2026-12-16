# IS 2.d.02 (b) - Auditoría de Identidad Digital y Huella en Internet (OSINT pasivo)

- Entidad / Cuenta objetivo: `jreisan780@g.educaand.es`
- Modalidad: Individual (informe confidencial)
- Autor: Esteban Francisco Altero García Mayor de Londoño 
- Fecha de investigación: 2026-12-16
- Versión: 1.0
- Límite de entrega (b): máximo 4 folios (8 caras) en PDF

## 1. Resumen ejecutivo

**Objetivo.** Evaluar la huella digital pública asociada al correo electrónico educativo `jreisan780@g.educaand.es` mediante técnicas exclusivamente pasivas, para determinar qué información podría aprovechar un atacante en campañas de ingeniería social (*Spear Phishing*) o reutilización de credenciales.

**Hallazgos clave.**
- La propia dirección revela información útil sin usar herramientas externas: pertenece a la Junta de Andalucía (EducaAnd / Séneca), usa Google Workspace for Education y sigue el patrón IdEA (`jreisan780`), que incluye inicial del nombre, letras de los apellidos y tres cifras.
- No se han detectado registros activos ni cuentas externas asociadas al correo en Epieos, Holehe ni GitHub, lo que indica una buena separación entre la cuenta del instituto y los servicios personales.
- Las búsquedas en Google (dorking), Yandex y Bing no han devuelto resultados indexados, y las coincidencias en WhatsMyName, Sherlock y EmailSherlock se descartaron tras verificar que eran falsos positivos.
- El correo no aparece en brechas de seguridad públicas consultadas en Have I Been Pwned (0 brechas) ni en DeHashed.

**Riesgo global.**
- Bajo en exposición directa de datos o credenciales, con un riesgo residual Medio-Bajo de ingeniería social contextual por la información implícita en el dominio educativo y el identificador IdEA.

**Recomendaciones prioritarias.**
- Mantener la cuenta `@g.educaand.es` aislada exclusivamente para tareas académicas, evitando usarla en registros externos.
- No reutilizar el identificador `jreisan780` como nombre de usuario en otras webs o foros.
- Comprobar la configuración de `git config user.email` antes de subir código a repositorios públicos de GitHub para no exponer el correo del centro.
- Activar la verificación en dos pasos (2FA) si la administración del dominio lo permite y desconfiar de avisos urgentes sobre claves de Séneca o Moodle.

## 2. Alcance, supuestos y reglas de compromiso

**Alcance.** Auditoría OSINT estrictamente pasiva sobre la cuenta `jreisan780@g.educaand.es` y su identificador `jreisan780`, realizada con consentimiento previo y por escrito del propietario. No se ha pivotado hacia búsquedas personales con el nombre completo fuera de lo autorizado.

**Fuentes permitidas.** Buscadores web (Google, Yandex, Bing), servicios de consulta pasiva de cuentas y correo (Epieos, Holehe, EmailSherlock), buscadores de alias (WhatsMyName, Sherlock), búsqueda pública en GitHub y bases de datos de brechas (Have I Been Pwned, DeHashed).

**Regla crítica.** Prohibida cualquier acción activa: no se han enviado correos, ni intentado accesos, ni forzado recuperaciones de cuenta. En el caso de Holehe, se desactivó expresamente la opción de recuperación de contraseñas para evitar enviar avisos al usuario objetivo.

**Minimización y privacidad.**
- El informe es confidencial y se entrega únicamente al docente y al compañero evaluador.
- No se incluyen datos personales adicionales ajenos al correo auditado ni enlaces a perfiles de terceros descartados como falsos positivos.

## 3. Metodología (ciclo OSINT)

Esta sección resume el proceso seguido según el ciclo OSINT: planificación, fuentes, adquisición, procesamiento, análisis y difusión.

### 3.1 Planificación y dirección

- **Preguntas guía:**
  - ¿Qué datos revela la propia estructura del correo (entorno, ubicación, proveedor y patrón de usuario)?
  - ¿Se ha utilizado el correo del instituto para registrarse en plataformas externas (GitHub, redes sociales, foros o servicios de Google)?
  - ¿Existe rastro público del correo o de su identificador en buscadores o repositorios de código?
  - ¿Aparece esta dirección en filtraciones de datos (*data breaches*) pasadas?
  - Con los datos obtenidos, ¿qué escenario de ingeniería social sería viable contra el propietario?

- **Criterios de priorización:**
  - Aparición de credenciales en brechas de seguridad.
  - Vínculos con cuentas personales o servicios externos.
  - Contexto aprovechable para ingeniería social dirigida.

- **Ventana temporal:**
  - Consulta realizada el: 2026-12-16.
  - Evidencias archivadas en: `evidencias/`.

### 3.2 Identificación de fuentes

| Categoría | Fuente / Herramienta | Qué se busca | Notas (pasivo) |
| --- | --- | --- | --- |
| Buscadores | Google (Dorking), Yandex, Bing | Menciones del correo, prefijo o perfiles indexados | Solo consultas sobre índices públicos |
| Correo y cuentas | Epieos, Holehe, EmailSherlock | Perfiles de Google y registros en plataformas externas | Holehe ejecutado sin recuperación de contraseñas; solo lectura |
| Repositorios | GitHub (buscador interno) | Correo o usuario en repositorios, código y *commits* | Solo consulta a contenido público |
| Alias / Usuarios | WhatsMyName, Sherlock | Reutilización del prefijo `jreisan780` como *nick* | Comprobación pasiva con verificación manual posterior |
| Brechas | Have I Been Pwned, DeHashed | Apariciones en filtraciones pasadas | Consulta de registros públicos sin probar accesos |

### 3.3 Adquisición (recopilación)

- Consultas realizadas (resumen):
  - Google Dorking: `"jreisan780@g.educaand.es"`, `"jreisan780"`, `intext:jreisan780`, `site:github.com OR site:linkedin.com jreisan780`.
  - Buscadores alternativos: búsqueda exacta del correo y del identificador en Yandex y Bing.
  - Comprobación de servicios y brechas: consultas directas con `jreisan780@g.educaand.es` en Epieos, Holehe, EmailSherlock, Have I Been Pwned y DeHashed.
  - Repositorios y alias: búsqueda de `jreisan780` y `jreisan780@g.educaand.es` en GitHub, y del prefijo `jreisan780` en WhatsMyName y Sherlock.

- Evidencias:
  - Se guardaron capturas de pantalla en `evidencias/` (incluyendo comprobaciones sin resultados para acreditar que las pruebas se realizaron).

### 3.4 Procesamiento y organización

- Normalización:
  - Se agruparon los resultados por área (infraestructura/entorno, servicios externos, buscadores/repositorios y brechas) y se registraron tanto los datos confirmados como las verificaciones negativas.

- Criterios de calidad y filtrado de falsos positivos:
  - Se priorizaron fuentes directas (Google Workspace, GitHub, HIBP) frente a herramientas automatizadas de enumeración de alias.
  - Hallazgos descartados: **WhatsMyName** y **Sherlock** devolvieron múltiples webs para `jreisan780`, pero al revisarlas manualmente eran falsos positivos (páginas genéricas o perfiles sin relación real). **EmailSherlock** también mostró supuestos resultados que se descartaron tras comprobar que no correspondían a ninguna cuenta real del objetivo.

### 3.5 Análisis e interpretación

- Correlaciones identificadas:
  - Dominio `g.educaand.es` + patrón IdEA (`jreisan780`) -> permite ubicar al objetivo en Andalucía, confirmar su entorno educativo en Google Workspace e inferir parte de sus apellidos y cifras identificativas, suficiente para un pretexto de *Spear Phishing* académico.
  - Ausencia de cuentas en Epieos/Holehe/GitHub + 0 brechas en HIBP/DeHashed -> confirma que la cuenta está aislada y no ofrece vía directa para ataques de reutilización de contraseñas (*credential stuffing*).

- Valoración de riesgo:
  - Alto: credenciales filtradas o datos suficientes para comprometer la cuenta con alta probabilidad.
  - Medio: información útil para construir un engaño creíble, pero que requiere pasos adicionales del atacante.
  - Bajo: exposición mínima o verificaciones negativas sin impacto directo.

### 3.6 Difusión

Este informe resume el proceso seguido, las evidencias recopiladas y las medidas de concienciación dirigidas al propietario de la cuenta. Su propósito es demostrar al compañero qué información se desprende de su correo académico y reforzar buenos hábitos de higiene digital.

## 4. Herramientas utilizadas

| Herramienta | Tipo | Uso concreto | Salida / evidencia |
| --- | --- | --- | --- |
| Google (Google Dorking) | Buscador | Buscar menciones del correo y prefijo en webs y perfiles | Sin resultados (ver Anexo 9.2) |
| Yandex / Bing | Buscadores alternativos | Repetir búsquedas evitando posibles filtros de Google | Sin resultados |
| Epieos | OSINT de correo / Google | Verificar perfil público de Google, foto o reseñas | `evidencias/Epieos.png` |
| Holehe | Verificación de registros | Comprobar altas en webs externas (sin recuperación de clave) | `evidencias/holehe.png` |
| EmailSherlock | OSINT de correo | Comprobar cuentas vinculadas al email | Falsos positivos descartados |
| GitHub | Buscador de repositorios | Buscar `jreisan780` y el correo en código, usuarios y *commits* | `evidencias/github.png` |
| WhatsMyName | Buscador de alias | Comprobar reutilización del identificador `jreisan780` | Falsos positivos descartados |
| Sherlock | Buscador de alias | Contrastar la existencia de perfiles con `jreisan780` | Falsos positivos descartados |
| Have I Been Pwned | Base de datos de brechas | Comprobar aparición del correo en filtraciones | `evidencias/haveibeenpwned.png` |
| DeHashed | Base de datos de brechas | Verificación adicional de filtraciones asociadas | `evidencias/dehashed.png` |

## 5. Resultados (hallazgos)

### 5.1 Identidades digitales (nicks, perfiles, cuentas)

| Campo | Contenido |
| --- | --- |
| ID | A-01 |
| Categoría | Identidad |
| Descripción | El prefijo `jreisan780` sigue el formato estándar del identificador IdEA de Séneca: inicial del nombre (`j`), tres primeras letras de cada apellido (`rei`, `san`) y tres dígitos (`780`). |
| Evidencia | Dirección facilitada para la auditoría (`jreisan780@g.educaand.es`) |
| Fecha evidencia | 2026-12-16 |
| Impacto | Permite a un atacante inferir datos nominales parciales y personalizar un correo de engaño sin consultar herramientas externas. |
| Riesgo | Medio-Bajo |
| Recomendación | No reutilizar `jreisan780` como nombre de usuario en plataformas externas para evitar correlaciones con cuentas personales. |

| Campo | Contenido |
| --- | --- |
| ID | A-02 |
| Categoría | Identidad / RRSS |
| Descripción | No se han localizado cuentas externas vinculadas al correo ni al identificador. Epieos y Holehe (con recuperación desactivada) no arrojaron registros. WhatsMyName, Sherlock y EmailSherlock devolvieron coincidencias que resultaron ser falsos positivos tras revisión manual. |
| Evidencia | `evidencias/Epieos.png`, `evidencias/holehe.png` |
| Fecha evidencia | 2026-12-16 |
| Impacto | Reduce de forma importante la superficie de ataque: un tercero no puede construir un perfil personal ni localizar redes sociales a partir de este correo. |
| Riesgo | Bajo |
| Recomendación | Mantener esta separación y no usar el correo educativo en redes sociales, foros o tiendas online. |

![Consulta en Epieos](../evidencias/Epieos.png)
![Resultado de Holehe](../evidencias/holehe.png)

### 5.2 Datos de contacto (emails, teléfonos, estructuras)

| Campo | Contenido |
| --- | --- |
| ID | A-03 |
| Categoría | Contacto |
| Descripción | Las búsquedas en Google (dorking), Yandex y Bing para `"jreisan780@g.educaand.es"` y `"jreisan780"` no devolvieron resultados públicos indexados ni teléfonos asociados. |
| Evidencia | Consultas registradas en el Anexo 9.2 |
| Fecha evidencia | 2026-12-16 |
| Impacto | El correo no está expuesto en listados públicos, reduciendo la probabilidad de recolección automática (*scraping*) o spam dirigido. |
| Riesgo | Bajo |
| Recomendación | Evitar publicar el correo en abierto en foros, perfiles web o documentos públicos. |

### 5.3 Dominios, subdominios y huella DNS (pasivo)

| Campo | Contenido |
| --- | --- |
| ID | A-04 |
| Categoría | Dominio / Infraestructura |
| Descripción | El dominio `g.educaand.es` corresponde a una cuenta educativa oficial de la Junta de Andalucía (EducaAnd / Séneca) alojada en Google Workspace for Education. |
| Evidencia | Estructura del dominio `g.educaand.es` |
| Fecha evidencia | 2026-12-16 |
| Impacto | Ubica geográficamente al objetivo en Andalucía, confirma su perfil educativo y revela el proveedor de correo, facilitando pretextos de *Spear Phishing* que suplanten a Séneca, Moodle Centros o Google Classroom. |
| Riesgo | Medio-Bajo |
| Recomendación | Verificar siempre el remitente y el dominio oficial antes de introducir credenciales de EducaAnd o IdEA. |

### 5.4 Huella documental y repositorios (documentos públicos)

| Campo | Contenido |
| --- | --- |
| ID | A-05 |
| Categoría | Documentos / Repositorios |
| Descripción | Se buscó tanto `jreisan780` como `jreisan780@g.educaand.es` directamente en GitHub (usuarios, código y *commits*) y mediante Google Dorks, sin encontrar repositorios, *commits* ni documentos públicos asociados. |
| Evidencia | `evidencias/github.png` |
| Fecha evidencia | 2026-12-16 |
| Impacto | Evita la fuga involuntaria del correo del centro en metadatos de proyectos o prácticas públicas. |
| Riesgo | Bajo |
| Recomendación | Revisar `git config user.email` antes de publicar repositorios y usar la dirección privada `noreply` de GitHub cuando proceda. |

![Búsqueda en GitHub](../evidencias/github.png)

### 5.5 Brechas y filtraciones (consulta pasiva)

| Campo | Contenido |
| --- | --- |
| ID | A-06 |
| Categoría | Brechas |
| Descripción | La consulta en Have I Been Pwned devolvió 0 brechas detectadas para `jreisan780@g.educaand.es`, y DeHashed tampoco mostró registros asociados. |
| Evidencia | `evidencias/haveibeenpwned.png`, `evidencias/dehashed.png` |
| Fecha evidencia | 2026-12-16 |
| Impacto | No existen indicios públicos de contraseñas antiguas filtradas ligadas a esta dirección. |
| Riesgo | Bajo |
| Recomendación | Usar una contraseña única para esta cuenta y activar 2FA si el administrador de EducaAnd lo permite. |

![Resultado en Have I Been Pwned](../evidencias/haveibeenpwned.png)
![Resultado en DeHashed](../evidencias/dehashed.png)

## 6. Resumen de riesgos

| ID | Hallazgo (resumen) | Riesgo | Prioridad | Acción recomendada |
| --- | --- | --- | --- | --- |
| A-04 | Entorno `g.educaand.es` (Andalucía / Google Workspace) | Medio-Bajo | P1 | Concienciación ante phishing sobre Séneca, Moodle y Classroom |
| A-01 | Patrón nominal IdEA en el prefijo `jreisan780` | Medio-Bajo | P1 | No reutilizar el identificador como *nick* en webs externas |
| A-05 | Revisión de huella en GitHub sin exposiciones | Bajo | P2 | Mantener buenas prácticas en `git config` / correo `noreply` |
| A-06 | 0 brechas detectadas en HIBP y DeHashed | Bajo | P2 | Mantener contraseña única y 2FA activo si está disponible |
| A-02 / A-03 | Sin cuentas externas ni resultados en buscadores | Bajo | P3 | Conservar el aislamiento entre correo académico y personal |

## 7. Conclusiones

- La cuenta `jreisan780@g.educaand.es` presenta una exposición digital muy baja: no aparece en brechas de datos, no está indexada en buscadores y no se ha utilizado para crear perfiles externos en servicios analizados.
- El principal valor de esta auditoría es comprobar que, incluso con una cuenta limpia y bien gestionada, la propia dirección de correo revela información de contexto (región, sistema educativo, proveedor Google y patrón IdEA).
- El único vector realista identificado a partir de estos datos es un ataque de *Spear Phishing* contextualizado en el entorno educativo andaluz (por ejemplo, falsos avisos de caducidad de contraseña de IdEA o incidencias en Moodle Centros).
- La fase de validación manual resultó clave para descartar falsos positivos en herramientas automatizadas como WhatsMyName, Sherlock y EmailSherlock.

## 8. Recomendaciones

**Quick wins (0-30 días)**
- Verificar si la cuenta de Google Workspace tiene habilitada la verificación en dos pasos (2FA) y confirmar que la contraseña no se comparte con otros servicios.
- Comprobar el correo configurado en Git local (`git config --global user.email`) para evitar filtrarlo por error en futuros repositorios públicos.

**Medio plazo (1-3 meses)**
- Mantener de forma estricta la separación de identidades: reservar `@g.educaand.es` solo para plataformas educativas y usar cuentas personales o alias para servicios externos.
- Evitar el uso del identificador `jreisan780` en nuevas altas de foros, redes o plataformas técnicas.

**Mejora continua**
- Comprobar periódicamente la cuenta en Have I Been Pwned y revisar siempre la URL oficial antes de iniciar sesión en Séneca, Moodle o Google Workspace.

## 9. Anexos

### 9.1 Registro de fuentes

| Fuente | URL | Fecha acceso | Nota |
| --- | --- | --- | --- |
| Google | https://www.google.com/ | 2026-12-16 | Consultas dorking sin resultados |
| Yandex | https://yandex.com/ | 2026-12-16 | Buscador alternativo sin resultados |
| Bing | https://www.bing.com/ | 2026-12-16 | Buscador alternativo sin resultados |
| Epieos | https://epieos.com/ | 2026-12-16 | Sin perfil público de Google asociado |
| Holehe | https://github.com/megadose/holehe | 2026-12-16 | Sin registros (recuperación desactivada) |
| EmailSherlock | https://www.emailsherlock.com/ | 2026-12-16 | Falsos positivos descartados |
| GitHub | https://github.com/ | 2026-12-16 | Sin usuarios, código ni *commits* |
| WhatsMyName | https://whatsmyname.app/ | 2026-12-16 | Falsos positivos descartados |
| Sherlock | https://github.com/sherlock-project/sherlock | 2026-12-16 | Falsos positivos descartados |
| Have I Been Pwned | https://haveibeenpwned.com/ | 2026-12-16 | 0 brechas detectadas |
| DeHashed | https://dehashed.com/ | 2026-12-16 | Sin registros asociados |

### 9.2 Consultas (dorks) empleadas

- `"jreisan780@g.educaand.es"`
- `"jreisan780"`
- `intext:jreisan780`
- `site:github.com OR site:linkedin.com jreisan780`

### 9.3 Evidencias (índice)

- `evidencias/`:
  - [Consulta en Epieos](../evidencias/Epieos.png) - Sin resultados para el correo auditado.
  - [Consulta en Holehe](../evidencias/holehe.png) - Sin registros detectados (opción de recuperación desactivada).
  - [Búsqueda en GitHub](../evidencias/github.png) - Sin resultados para `jreisan780` ni `jreisan780@g.educaand.es`.
  - [Consulta en Have I Been Pwned](../evidencias/haveibeenpwned.png) - 0 brechas detectadas.
  - [Consulta en DeHashed](../evidencias/dehashed.png) - Sin apariciones en filtraciones.
