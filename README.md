# JUEGOS CIBERSEGURIDAD

Juegos educativos de ciberseguridad, en un solo archivo HTML, que se juegan en el navegador (escritorio o móvil).

**▶️ Jugar ahora:** https://alexcornejo1987.github.io/JUEGOS-CIBERSEGURIDAD/soc-blue-team/

| Juego | Qué enseña | Enlace |
| --- | --- | --- |
| **SOC DEFENDER — Blue Team** | Triaje de alertas y respuesta a incidentes en un SOC Nivel 1 | [Jugar](https://alexcornejo1987.github.io/JUEGOS-CIBERSEGURIDAD/soc-blue-team/) |

---

# SOC DEFENDER — Blue Team

Simulador educativo de **Microsoft Sentinel + SOAR** para un analista de SOC Nivel 1. El SIEM detecta los ataques, abre los incidentes y tú investigas en **Registros (KQL)**, contienes con **playbooks de Automatización** y cierras el caso.

**▶ Jugar ahora:** https://alexcornejo1987.github.io/JUEGOS-CIBERSEGURIDAD/soc-blue-team/

> Versión 2.2 · 6 oleadas · 2 modos (aprendizaje y experto) · tutorial guiado · tema claro u oscuro · 1280×720 (escritorio o móvil en horizontal).

## Cómo funciona

- **El SIEM da la alarma.** Las reglas analíticas evalúan la telemetría y, cuando coincide un ataque, crean un incidente con severidad, tácticas MITRE, entidades y alertas. Suena la alarma y aparece en la cola.
- **La guía de respuesta te dice qué conseguir.** Tú eliges la consulta, el playbook y el activo correcto: la respuesta se construye en la consola.
- **Todo se hace en la consola.** Incidentes, entidades, cronología, conclusiones, Registro de actividad, Tareas, Registros KQL, Análisis, Automatización (playbooks y reglas), Conectores de datos e Inteligencia sobre amenazas.
- **SOAR real.** 16 playbooks con desencadenador de Microsoft Sentinel, parámetros y acciones de Defender for Endpoint, Entra ID, Azure Firewall, WAF, Azure Backup, Intune, Key Vault y Active Directory.
- **Consecuencias.** Aislar un host sano, bloquear servicios de Microsoft o rotar `krbtgt` sin motivo resta activos críticos. Si llegan a 0, el turno se cierra como **contención fallida**.
- **Dos formas de jugar.** Un modo aprendizaje con tutorial y sin reloj, y un modo experto cronometrado, sin guía y con menos activos.

## Dos modos de juego

| | **Aprendizaje** | **Experto** |
| --- | --- | --- |
| Para quién | Primer turno en Sentinel | Analista que ya conoce el flujo |
| Tutorial | **NOVA** explica la consola en 19 pasos | No |
| Guía de respuesta | Visible | Oculta |
| Pistas | Gratis | Desactivadas |
| SLA por incidente | Sin límite | 4 minutos |
| Activos críticos | 5 | 3 |
| Ritmo de oleadas | 8 s la primera, 18 s entre casos | 5 s y 5 s |
| Reloj del turno | Se detiene durante el tutorial | Corre siempre |

El modo se elige en la portada y también se puede consultar en **Configuración**. El tutorial se puede repetir desde **? → Ver tutorial** o con el botón **Repetir tutorial** de la barra lateral (solo en aprendizaje), y se puede saltar a cualquiera de sus **6 capítulos** desde la etiqueta del capítulo en la burbuja de NOVA.

## Tema claro u oscuro

La consola tiene dos paletas opcionales:

- **Oscuro** (por defecto): el tema oscuro del portal de Microsoft Defender.
- **Claro**: el aspecto claro del portal de Azure, con fondo gris, tarjetas blancas y azul de Microsoft.

Se cambia con el icono **sol/luna** de la barra superior, con los botones **Claro/Oscuro** de Configuración o con la tecla `T`. La preferencia queda guardada en el navegador. La portada de arte pixel se mantiene oscura siempre para no romper la ilustración.

## Cómo se juega, paso a paso

1. **Elige modo en la portada.** **APRENDER A JUGAR** abre el briefing y el tutorial de NOVA; **MODO EXPERTO** empieza el turno cronometrado. `Enter` inicia el modo aprendizaje.
2. **Aprende la consola.** NOVA explica la barra superior, la barra lateral, cada categoría del panel, la cola de incidentes, la ficha del caso, Registros, la guía y el cierre, en 19 pasos agrupados en 6 capítulos (Introducción, El panel, El incidente, Investigación, Configuración y Respuesta y cierre). El reloj no corre mientras el tutorial está abierto; puedes avanzar con **Siguiente**, `→` o `Enter`, retroceder con **Anterior**, cambiar de capítulo desde la etiqueta superior o saltarlo con **Esc**.
3. **Entra al SOC.** La consola abre en **Información general**. Las reglas corren cada 5 minutos y el registro en vivo muestra la ingesta.
4. **Espera la alarma.** A los pocos segundos una regla dispara: aparece una notificación, el contador de **Incidentes** se enciende y la **Guía de respuesta** se activa (en aprendizaje). Haz clic en el aviso o en la campana para abrir el incidente.
5. **Haz triaje.** Revisa la regla que lo creó, la severidad, las tácticas, las entidades (dispositivo, cuenta, IP, URL, archivo), la cronología, las alertas y las **conclusiones principales**. Abrir el incidente ya puntúa.
6. **Confirma el alcance en Registros.** La guía te indica qué tabla mirar (en aprendizaje). Usa una **consulta de ejemplo** o escribe KQL y pulsa **Ejecutar**. Ahí verás la baliza de 47 s, el éxito de inicio de sesión entre el spray, los archivos `.locked`, las consultas TXT o los tickets Kerberos.
7. **Contén con SOAR.** Pulsa **Ejecutar playbook** en la guía o en *Acciones del incidente*. Elige el playbook, escribe o elige el parámetro (host, cuenta, IP, dominio, regla) y ejecútalo. El diseñador lógico muestra el flujo y el resultado.
8. **Subsana la causa raíz.** Aísla y bloquea no basta: aplica la medida de remediación (macros, MFA, parche web, rotación de secretos, gMSA, restricción DNS…).
9. **Cierra el incidente.** Clasifica **Positivo verdadero – actividad sospechosa**, añade un comentario y pulsa **Aplicar**. Si faltan medidas, el ataque continúa y el incidente **se reabre**.
10. **Siguiente oleada.** Al cerrar, el SIEM sigue trabajando y lanza la siguiente oleada. Al terminar las 6, verás el **Informe de turno**: contenidos, MTTR, pistas, reaperturas, activos, puntos y rango.

## La consola

| Vista | Qué contiene |
| --- | --- |
| **Información general** | KPIs de incidentes, ingesta, reglas activas, cola unificada, automatización, conectores y registro en vivo |
| **Incidentes** | Cola con severidad, Id. de incidente, título, alertas, estado y SLA (experto); KPIs de abiertos/nuevos/activos y filtros. Al abrir: panel de detalles, entidades, cronología, conclusiones, incidentes similares |
| **Registros** | Tablas de Log Analytics, editor KQL con resaltado, consultas de ejemplo, rango temporal y resultados en tabla |
| **Análisis** | Reglas programadas: consulta KQL, mapeo de entidades, frecuencia e incidentes generados |
| **Automatización** | Reglas de automatización (orden, desencadenador, condiciones, acciones) y playbooks con diseñador lógico |
| **Búsqueda** | Biblioteca de consultas de caza y marcadores |
| **Conectores de datos** | 9 conectores: Microsoft Defender XDR, Entra ID, AMA, Office 365, Azure Firewall, DNS, Defender for Cloud, MDTI y Syslog/CEF (en advertencia) |
| **Inteligencia sobre amenazas** | Indicadores con confianza y botón para bloquear el IOC |
| **Configuración** | Espacio de trabajo, retención, UEBA, integración con Defender, automatización, apariencia y modo de juego |

Detalles que también están simulados: **Investigar** (grafo de entidades), **Registro de actividad**, **Tareas**, comentarios, propietario/estado/severidad del incidente y **SLA** en modo experto.

## Fidelidad con Microsoft Sentinel

La interfaz sigue la consola de **Microsoft Sentinel en el portal de Microsoft Defender**, con dos paletas: oscura (portal de Defender) y clara (portal de Azure). No es una maqueta genérica:

- **Navegación real:** General (Información general, Registros), Gestión de amenazas (Incidentes, Búsqueda, Inteligencia sobre amenazas) y Configuración (Conectores de datos, Análisis, Automatización, Configuración).
- **Cola de incidentes:** KPIs de abiertos, nuevos y activos; barra de incidentes abiertos por severidad; filtros de severidad y estado; columnas Severidad, Id. de incidente, Título, Alertas, Estado y Creado; paginación.
- **Detalle del incidente:** panel izquierdo con Severidad, Estado y Propietario, Evidencia (eventos, alertas, marcadores), entidades, tácticas y botón **Investigar**; pestañas **Información general** y **Entidades**; **Acciones del incidente**; cronología, entidades, conclusiones principales e incidentes similares; botones **Actualizar**, **Registros**, **Tareas** y **Registro de actividad**.
- **Cierre:** la clasificación obligatoria usa los valores reales: positivo verdadero, positivo benigno, falso positivo por lógica o por datos, e indeterminado.
- **IDs numéricos** de incidente (653712, 653715…) como en el producto real.
- **Temas:** la paleta clara reproduce el aspecto del portal de Azure (fondo gris, tarjetas blancas, azul #0078d4); la oscura, el modo oscuro del portal de Defender.

El tutorial de NOVA, los modos aprendizaje/experto, el SLA y los activos críticos son mecánicas del juego, no del producto. Es una recreación educativa: los controles secundarios están abreviados y no se ejecuta nada contra Azure. Referencias: [Investigar incidentes](https://learn.microsoft.com/azure/sentinel/investigate-incidents), [Triaje y cierre de incidentes](https://learn.microsoft.com/azure/sentinel/incident-navigate-triage) y [Sentinel en el portal de Defender](https://learn.microsoft.com/azure/sentinel/microsoft-sentinel-defender-portal).

## Reglas KQL que entiende el simulador

`where`, `project`, `order by` / `sort by`, `take` / `limit`, `summarize` (`count`, `dcount`, `sum`, `avg`, `min`, `max`) `by`, `distinct` y `count`. Operadores: `==`, `!=`, `=~`, `>`, `<`, `>=`, `<=`, `contains`, `has`, `startswith`, `endswith`, `in`, `isempty`, `isnotempty`, `ago()` y `matches regex`. Si una tabla o columna no existe, verás un error de semántica como en Registros.

Tablas disponibles: `SecurityAlert`, `SecurityEvent`, `SecurityIncident`, `SigninLogs`, `AuditLogs`, `DeviceProcessEvents`, `DeviceFileEvents`, `DeviceNetworkEvents`, `DeviceLogonEvents`, `EmailEvents`, `CommonSecurityLog`, `DnsEvents`, `ThreatIntelligenceIndicator` y `AzureActivity`.

## Las 6 oleadas

| Incidente | Severidad | Qué verás |
| --- | --- | --- |
| `653712` · Macro de Office abre canal C2 en WS-042 | Alta | `winword.exe` → PowerShell codificado, baliza cada 47 s a `update-check.ru` |
| `653715` · Cifrado masivo y propagación SMB desde FILE-01 | Alta | Archivos `.locked`, `lockbit.exe` y `svc_backup` en SecurityEvent 5145 |
| `653719` · Password spray contra VPN SSL con acceso exitoso | Media | Miles de fallos 50126 y un único éxito de `a.rios` desde Rusia |
| `653723` · SQLi con UNION SELECT en el portal de proveedores | Alta | WAF 942100 en modo detección, respuestas de 12,4 KB |
| `653727` · Túnel DNS y exfiltración desde DC-01 | Alta | Consultas TXT a `cdn-sync.xyz` y rundll32 sin firma |
| `653731` · Kerberoasting y abuso de la cuenta `svc_admin` | Alta | 4769 masivos con RC4 desde la VLAN de invitados |

<details>
  <summary>Soluciones (spoiler)</summary>

  | Incidente | Medidas de contención | Remediación |
  | --- | --- | --- |
  | PHISH | Aislar `WS-042` · bloquear `185.220.101.47` / `update-check.ru` | Bloquear macros de Office desde Internet en `NEXO-FINANCE` |
  | RANSOM | Aislar `FILE-01` · revocar `svc_backup` | Restaurar desde backup inmutable de `FILE-01` |
  | SPRAY | Bloquear `45.155.205.0/24` · revocar `a.rios` | Exigir MFA y smart lockout en el tenant |
  | WEB | Activar WAF 942100 en bloqueo · parchear `WEB-DMZ` | Rotar el secreto de `db_app` |
  | DNS | Sinkhole de `cdn-sync.xyz` · aislar `DC-01` | Restringir DNS saliente en `DC-01` |
  | KERB | Revocar `svc_admin` · rotar `krbtgt` | Migrar `svc_admin` a gMSA |

  Un playbook con el activo equivocado genera una interrupción real (por ejemplo, aislar un host sano) y resta un activo crítico.
</details>

## Controles

| Acción | Ratón / táctil | Teclado |
| --- | --- | --- |
| Navegar entre vistas | Menú lateral | `1` Información general · `2` Registros · `3` Incidentes · `4` Búsqueda · `5` Inteligencia sobre amenazas · `6` Conectores de datos · `7` Análisis · `8` Automatización · `9` Configuración |
| Elegir modo | Tarjetas de la portada | `Enter` = aprendizaje |
| Tutorial de NOVA | Botones **Anterior/Siguiente/Saltar** · capítulo desplegable · **Repetir tutorial** en la barra lateral | `←` `→` `Enter`, `Esc` para saltar |
| Cambiar tema | Icono sol/luna · Configuración | `T` |
| Abrir un incidente | Clic en la fila o en el aviso | — |
| Ejecutar una consulta | Botón **Ejecutar** | `Ctrl+Enter` en el editor |
| Editar la consulta | Clic en el editor | Escribir, `Enter` nueva línea, `Esc` salir |
| Desplazar tablas | Rueda o arrastrar | — |
| Cerrar ventanas | Clic fuera o `X` | `Esc` |
| Ayuda | Botón `?` | `?` o `H` |
| Silenciar | — | `M` |
| Avanzar en portada / informe | Botones | `Enter` |

Todo funciona con un dedo: las consultas de ejemplo evitan escribir KQL en el móvil y los playbooks ofrecen los activos del incidente como sugerencias.

## Puntuación

| Concepto | Puntos |
| --- | --- |
| Triaje (abrir el incidente) | +80 |
| Confirmar el alcance en Registros | +120 |
| Cada medida de contención | +150 |
| Remediación de causa raíz | +220 |
| Cierre correcto | +420 |
| Bonus de SLA | Hasta +150 según el tiempo restante (solo experto) |
| Pista de la guía | Gratis en aprendizaje · no disponible en experto |
| Playbook sin efecto útil | −80 y, si causa impacto, −1 activo |

En **aprendizaje** no hay SLA, empiezas con **5 activos** y las pistas son gratis. En **experto** cada incidente tiene **4 minutos de SLA** y empiezas con **3 activos**: si el SLA vence o un playbook hiere un activo, pierdes uno; al llegar a 0, el informe final es **CONTENCIÓN FALLIDA**.

## Aviso

**Simulación educativa.** No se ejecuta ningún comando real, no hay malware y las IP y dominios son ficticios. Los productos y flujos representados (Microsoft Sentinel, Defender XDR, Defender for Endpoint, Entra ID, Azure Firewall, Application Gateway WAF, Azure Backup, Intune, Key Vault, Logic Apps y Active Directory) se usan como referencia del SOC real; las técnicas, KQL, entidades, tácticas MITRE y playbooks reflejan prácticas habituales de un SOC Nivel 1.

## Sobre el proyecto

Hecho con **DSH Game Studio**: Canvas 2D y JavaScript puro, un único HTML autocontenido, sin dependencias externas ni telemetría. La portada es una ilustración **pixel art original** del escudo Sentinel con radar, alertas y sala SOC.

- Repositorio: https://github.com/alexcornejo1987/JUEGOS-CIBERSEGURIDAD
- Edición local: `export/soc-defender-blue-team.html`
