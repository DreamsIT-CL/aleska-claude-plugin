---
name: aleskadata
description: Consultar ALESKAData (proyectos, equipos y partes, WhatsHappening, planificación de inspecciones, mediciones TML, FlightInformation, estados y avance, RER/flashes, reportes de turno, PDF y SpiderMax) a través del MCP de ALESKAData. Usar cuando el usuario pregunte por sus proyectos industriales, equipos, inspecciones, TML, RER, atrasos o reportes de ALESKAData.
---

# ALESKAData

Las herramientas, las vistas y las reglas detalladas vienen del servidor MCP
`aleskadata` (`https://mcp.aleskadata.com/mcp`); sus instrucciones de servidor
mandan sobre este skill. Este skill fija el orden de trabajo en Claude. Nunca
inventes datos ni IDs que no hayan devuelto las herramientas.

## 1. Autenticación (siempre primero)

Todas las herramientas requieren la sesión OAuth del usuario en ALESKA Identity.

- Si las herramientas del servidor `aleskadata` no aparecen, o una llamada
  responde que falta autenticación (`invalid_token`, 401, sesión revocada),
  **detente** y pide al usuario que inicie sesión antes de seguir:
  - **Claude Code:** ejecutar `/mcp`, elegir `plugin:aleskadata:aleskadata`
    y **Authenticate** (o `claude mcp login` desde la terminal).
  - **Claude (web, escritorio, móvil):** *Ajustes → Conectores → ALESKAData →
    Conectar*.
- `insufficient_scope` significa que la cuenta no tiene `aleska.read`: no
  reintentes; explícalo.
- No pidas contraseñas ni tokens en el chat y no intentes otra cuenta.
- Tras iniciar sesión, reintenta la misma consulta.

## 2. Confirmar el proyecto

Ningún dato se consulta sin compañía, nodo y proyecto elegidos explícitamente
por el usuario en esta conversación.

- **Con vistas (Claude web y escritorio):** llama a `get_project_selector`,
  deja que el usuario elija en la vista y termina el turno sin texto adicional.
  La vista valida la selección con `select_project`.
- **Sin vistas (Claude Code, o si la vista no aparece):** usa
  `get_project_selector_text` (compañía → nodo → proyecto, pasando
  `companyId` y `branchId` según avanza), muestra los ítems numerados, espera
  la elección en cada nivel y valida con `select_project_text` y
  `confirmedByUser=true`.
- No elijas por el usuario aunque haya una sola opción. No deduzcas el
  proyecto del perfil, de una mención `@` ni de otro chat. Reutiliza la
  selección confirmada mientras siga en esta conversación; para cambiarla,
  vuelve a abrir el selector.

### Menciones (equipos adjuntos)

En Claude, las menciones de ALESKAData se adjuntan desde el menú **+ →
ALESKAData**: muestra el proyecto guardado para menciones (el último
validado con `select_project` o `select_project_text`, o configurado con
`set_mention_configuration`) y hasta 100 de sus equipos planificados. Un
recurso adjunto `aleska://projects/...` identifica proyecto y equipo, pero
**no confirma** el proyecto del chat: si no hay proyecto confirmado o no
coincide, abre el selector como en el paso 2. Con el proyecto confirmado, usa
el `equipmentId` adjunto y resuelve la aplicación con `list_applications`.

## 3. Consultar y responder

Con el proyecto confirmado, resuelve la aplicación autorizada con
`list_applications` y luego usa la herramienta adecuada. Las que tienen vista
tienen alternativa en texto para Claude Code:

| Pregunta | Con vistas | Sin vistas |
| --- | --- | --- |
| WhatsHappening · Estado de equipos como tarjetas | `show_planned_equipment_status_board` | `get_equipments_by_status` |
| Equipos y partes | `get_equipment_tree` | `list_equipment`, `list_planned_parts` |
| Matriz TML de un método | `get_tml_table` | `get_tml_table_text` |
| FlightInformation TML | `get_tml_flight_information` | igual (también en móvil) |
| Resumen, estados, atrasos, RER abiertos | `get_project_summary` | igual |
| Detalle, logística, plan de inspección | `get_equipment_detail`, `get_equipment_logistics`, `get_inspection_plan` | igual |
| RER / flashes y documentos | `list_flashes` → `get_flash_detail` → `get_flash_pdf`, `get_flash_attachments_zip`, `get_flash_consolidated_pdf` | igual |
| Avance y reportes de turno | `get_work_progress`, `list_shift_report_configurations`, `get_shift_report_pdf` | igual |

Reglas:

- Usa solo IDs devueltos en esta conversación y mantén juntos `companyId`,
  `branchId` y `projectId` de la misma selección.
- Para la matriz TML usa el `plannedAssetMethodId` de `list_planned_parts`.
  `S/A` solo con `pointStatus = 3`; `null` es sin medición. Ante un error,
  informa el error y su `requestId`; no fabriques mediciones.
- Respeta los métodos que devuelve la API; una parte sin métodos visibles no
  prueba que no tenga planificación.
- Los PDF y ZIP se entregan como enlaces HTTPS temporales; indícalo.

## 4. Vistas interactivas (MCP Apps)

Cuando una vista ya presenta lo pedido (selector, árbol, WhatsHappening, TML,
FlightInformation, SpiderMax), la vista es la respuesta: no repitas su
contenido como tabla ni lista. Tras `get_tml_flight_information`, termina el
turno sin texto adicional.

SpiderMax (`abrir_spidermax`) solo se abre con un proyecto confirmado en este
chat. Pedir el modelo 3D de un equipo carga solo la geometría con
`cargar_equipo_spidermax`; carga puntos TML con `cargar_puntos_spidermax`
únicamente si el usuario los pide.

## Límites

ALESKAData es de solo lectura desde Claude: no modifica mediciones, estados ni
informes, y no envía correos. Si el usuario lo pide, explícalo y ofrece la
consulta o la exportación autorizada. Si pide datos de una empresa o proyecto
que no aparece en su selector, explica que solo puede consultar proyectos
autorizados para su cuenta.
