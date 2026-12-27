<div align="center">

[English](README.md) · [Português](README.pt.md) · **🌐 Español**

<img src="assets/banner-es.svg" alt="Automatizaciones LinkedIn — Matheus Mello" width="100%">

*Nueve automatizaciones de LinkedIn con skills integradas para agentes de IA que preparan todo y no envían nada por su cuenta: publicaciones, conexiones, mensajes, cumpleaños y ocasiones, comentarios, monitorización de ofertas y auditoría de perfil, cada una con aprobación humana, registro y reglas claras de parada.*

<a href="https://www.linkedin.com/in/matheusmello00/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:m.mello00@outlook.com"><img src="https://img.shields.io/badge/Email-Say%20hello-6D1A36?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>

<img src="https://img.shields.io/github/stars/matheusmello00/LinkedIn-Automations?label=Stars&style=flat-square&color=6B7B3A" alt="Stars">

</div>

---

## 🧭 Empieza por el trabajo que tienes entre manos

| Quieres… | Usa | Pide |
|---|---|---|
| Publicar sobre trabajo real | [`post-writer`](skills/post-writer/SKILL.md) | Escribe una publicación breve sobre este lanzamiento, solo a partir de estos hechos. |
| Crecer tu red sin chocar con los límites | [`connection-outreach`](skills/connection-outreach/SKILL.md) | Encuentra personas de tu área y ciudad, verifica cada perfil y muéstrame la lista antes de invitar a nadie. |
| Dar la bienvenida a quienes aceptaron tus invitaciones | [`acceptance-thank-you`](skills/acceptance-thank-you/SKILL.md) | Revisa quién aceptó, clasifica cada perfil y muestra los mensajes de agradecimiento. |
| Enviar un mensaje o hacer seguimiento | [`direct-messages`](skills/direct-messages/SKILL.md) | Escribe un primer mensaje corto para esta persona, a partir de su perfil. |
| Felicitar cumpleaños, nuevos puestos y ascensos | [`occasion-greetings`](skills/occasion-greetings/SKILL.md) | Prepara la lista de ocasiones de hoy con una felicitación personal para cada persona, para mi aprobación. |
| Mantener visibilidad con comentarios de sustancia | [`comment-engagement`](skills/comment-engagement/SKILL.md) | Encuentra publicaciones donde tenga algo real que aportar y redacta los comentarios. |
| Seguir ofertas relevantes | [`job-monitor`](skills/job-monitor/SKILL.md) | Revisa las ofertas de esta semana contra mis criterios y verifica cada enlace. |
| Alinear tu perfil con tu CV | [`profile-audit`](skills/profile-audit/SKILL.md) | Audita mi perfil contra mi CV y propone un único paquete de aprobación. |

## 🤖 Automatizaciones (skills integradas, listas para ejecutar)

Nadie instala cincuenta skills; ejecuta una automatización que resuelve un
problema. Cada automatización integra las skills que necesita, más cadencia,
registro, gate de aprobación y reglas de parada. Empieza por una, primero en
dry-run ([START_HERE.md](START_HERE.md)).

| Automatización | Qué hace | Cadencia |
|---|---|---|
| [`network-growth`](automations/network-growth/README.md) | Candidatos verificados, aprobación de la lista completa, lotes pequeños de invitaciones, conteo de pendientes | Semanal |
| [`acceptance-thank-you`](automations/acceptance-thank-you/README.md) | Clasifica nuevas conexiones desde el perfil abierto, vista previa, agradece una vez | Diaria |
| [`occasion-greetings`](automations/occasion-greetings/README.md) | Cumpleaños, nuevos puestos, ascensos: lista personal, aprobada, enviada una a una | Diaria |
| [`job-monitor`](automations/job-monitor/README.md) | Ofertas y publicaciones de contratación contra tus criterios, cada enlace verificado, solo informe | Diaria/semanal |
| [`weekly-content`](automations/weekly-content/README.md) | Una publicación breve + comentarios de sustancia, aprobación del texto exacto | Semanal |
| [`profile-audit`](automations/profile-audit/README.md) | Perfil contra tu CV, un paquete de aprobación, verificado tras recargar | Mensual |
| [`inbox-triage`](automations/inbox-triage/README.md) | DMs y respuestas clasificadas, redactadas, aprobadas, registradas | Diaria |
| [`post-analytics`](automations/post-analytics/README.md) | Autopsia semanal de publicaciones, interacciones nombradas, próximo brief con datos | Semanal |
| [`signal-warm-list`](automations/signal-warm-list/README.md) | Visitas al perfil, interacción y cambios de puesto en lista cálida verificada | 2x por semana |

## 🔌 Se ejecuta en tu agente

El manual es un `SKILL.md` y el registro es un archivo simple, así que estas
automatizaciones son portables entre agentes. El soporte depende de cinco
capacidades: navegador con sesión, programación, registro persistente, manual
reutilizable y gate de aprobación. Matriz completa y configuración por
herramienta: [`docs/tools.md`](docs/tools.md) y
[`adapters/`](adapters/README.md). Verificado en diciembre de 2026.

| Herramienta | Soporte | Nota |
|---|---|---|
| **Muse** | **Completo** | Runtime de referencia: programación, registro, tarjetas de aprobación |
| **Manus** | **Completo, con notas** | Automations + Agent Skills; créditos medidos, prefiere Browser Operator en LinkedIn |
| **Grok Bot** | **Completo, con notas** | Routines + skills + aprobaciones; desde $30/mes, los bots comparten un ordenador en la nube |
| Claude in Chrome / Cowork | Parcial | Las ejecuciones recurrentes exigen el ordenador despierto con Chrome abierto |
| ChatGPT (agent / Work) | Parcial | Tareas programadas; la disciplina del registro es tuya |
| Gemini in Chrome + Tasks | Parcial | Importa `SKILL.md`; Tasks/auto browse aún fuera del EEE |
| Perplexity Comet / Computer | Parcial | Los Shortcuts son manuales; las tareas recurrentes son consultas |
| Fellou | Parcial | Tareas de navegador programadas |
| Lindy / Gumloop / Relevance AI | Constructor | Monta el manual como workflow con pasos de aprobación |
| n8n / Make / Zapier | Constructor | Añade un paso de navegador para acciones en LinkedIn |
| Browser Use / Skyvern | Desarrollador | Tú alojas programación, registro y gates |

## 🧱 Principios de diseño

Estas skills nacieron de automatizaciones de LinkedIn en producción, y de los fallos que las moldearon: un enlace de perfil inválido, un mensaje enviado con texto inventado, un límite semanal de invitaciones alcanzado a mitad de un lote. Cada regla codifica la corrección.

1. **Borrador primero, siempre.** El agente investiga, verifica y redacta. Nada se publica, envía o invita sin aprobación registrada del contenido exacto o de la lista completa.
2. **Verificar y persistir.** Un perfil, enlace o clasificación verificado pero no guardado cuenta como no verificado. Las URL finales y la evidencia se guardan con su fecha de comprobación.
3. **El registro es la máquina de estados.** Cada persona tiene un estado explícito, que solo cambia cuando la acción que lo define ocurrió de verdad, con evidencia y fecha. Nadie es invitado, agradecido o felicitado dos veces.
4. **Lo ambiguo se queda ambiguo.** Un perfil que no se puede abrir o clasificar con evidencia queda en espera y se reporta, nunca se adivina.
5. **Parar limpio.** Límites de la plataforma, avisos, checkpoints o bloqueos de acceso detienen la ejecución de inmediato, con un informe parcial exacto. Sin sondear, sin rodeos.
6. **Sin scraping, sin acciones masivas.** Lotes pequeños, topes diarios y señales que el usuario ya puede ver. Estas skills aceleran el trabajo de criterio; no disparan a desconocidos.

## 📦 Cómo está construida cada skill

Todas siguen la especificación abierta [Agent Skills](https://agentskills.io/specification), así que funcionan en cualquier asistente compatible (Claude Code, Codex, Cursor y otros). Cada skill es una carpeta con un `SKILL.md`: frontmatter más el playbook que sigue el agente.

## ⚠️ Uso responsable

Los términos de LinkedIn restringen la actividad automatizada. Estas skills están diseñadas para mantener a un humano al control de cada acción consecuente y bien dentro de los límites de la plataforma, pero cómo las ejecutas es tu responsabilidad. Si la plataforma avisa o restringe tu cuenta, para.

## 👤 Autor

Creadas y usadas por [Matheus Mello](https://www.linkedin.com/in/matheusmello00/), Senior Product Manager y Agile Coach. Licencia MIT: úsalas, adáptalas y mantén los gates.
