# JUEGOS CIBERSEGURIDAD

Juegos educativos de ciberseguridad, en un solo archivo HTML, que se juegan en el navegador (escritorio o móvil).

**▶️ Jugar ahora:** https://alexcornejo1987.github.io/JUEGOS-CIBERSEGURIDAD/soc-blue-team/

| Juego | Qué enseña | Enlace |
| ---

# SOC DEFENDER â€” Blue Team

Simulador educativo de **Microsoft Sentinel + SOAR** para un analista de SOC Nivel 1. El SIEM detecta los ataques, abre los incidentes y tÃº investigas en **Registros (KQL)**, contienes con **playbooks de AutomatizaciÃ³n** y cierras el caso.

**â–¶ Jugar ahora:** https://alexcornejo1987.github.io/JUEGOS-CIBERSEGURIDAD/soc-blue-team/

> VersiÃ³n 2.2 Â· 6 oleadas Â· 2 modos (aprendizaje y experto) Â· tutorial guiado Â· tema claro u oscuro Â· 1280Ã—720 (escritorio o mÃ³vil en horizontal).

## CÃ³mo funciona

- **El SIEM da la alarma.** Las reglas analÃ­ticas evalÃºan la telemetrÃ­a y, cuando coincide un ataque, crean un incidente con severidad, tÃ¡cticas MITRE, entidades y alertas. Suena la alarma y aparece en la cola.
- **La guÃ­a de respuesta te dice quÃ© conseguir.** TÃº eliges la consulta, el playbook y el activo correcto: la respuesta se construye en la consola.
- **Todo se hace en la consola.** Incidentes, entidades, cronologÃ­a, conclusiones, Registro de actividad, Tareas, Registros KQL, AnÃ¡lisis, AutomatizaciÃ³n (playbooks y reglas), Conectores de datos e Inteligencia sobre amenazas.
- **SOAR real.** 16 playbooks con desencadenador de Microsoft Sentinel, parÃ¡metros y acciones de Defender for Endpoint, Entra ID, Azure Firewall, WAF, Azure Backup, Intune, Key Vault y Active Directory.
- **Consecuencias.** Aislar un host sano, bloquear servicios de Microsoft o rotar `krbtgt` sin motivo resta activos crÃ­ticos. Si llegan a 0, el turno se cierra como **contenciÃ³n fallida**.
- **Dos formas de jugar.** Un modo aprendizaje con tutorial y sin reloj, y un modo experto cronometrado, sin guÃ­a y con menos activos.

## Dos modos de juego

| | **Aprendizaje** | **Experto** |
| --- | --- | --- |
| Para quiÃ©n | Primer turno en Sentinel | Analista que ya conoce el flujo |
| Tutorial | **NOVA** explica la consola en 19 pasos | No |
| GuÃ­a de respuesta | Visible | Oculta |
| Pistas | Gratis | Desactivadas |
| SLA por incidente | Sin lÃ­mite | 4 minutos |
| Activos crÃ­ticos | 5 | 3 |
| Ritmo de oleadas | 8 s la primera, 18 s entre casos | 5 s y 5 s |
| Reloj del turno | Se detiene durante el tutorial | Corre siempre |

El modo se elige en la portada y tambiÃ©n se puede consultar en **ConfiguraciÃ³n**. El tutorial se puede repetir desde **? â†’ Ver tutorial** o con el botÃ³n **Repetir tutorial** de la barra lateral (solo en aprendizaje), y se puede saltar a cualquiera de sus **6 capÃ­tulos** desde la etiqueta del capÃ­tulo en la burbuja de NOVA.

## Tema claro u oscuro

La consola tiene dos paletas opcionales:

- **Oscuro** (por defecto): el tema oscuro del portal de Microsoft Defender.
- **Claro**: el aspecto claro del portal de Azure, con fondo gris, tarjetas blancas y azul de Microsoft.

Se cambia con el icono **sol/luna** de la barra superior, con los botones **Claro/Oscuro** de ConfiguraciÃ³n o con la tecla `T`. La preferencia queda guardada en el navegador. La portada de arte pixel se mantiene oscura siempre para no romper la ilustraciÃ³n.

## CÃ³mo se juega, paso a paso

1. **Elige modo en la portada.** **APRENDER A JUGAR** abre el briefing y el tutorial de NOVA; **MODO EXPERTO** empieza el turno cronometrado. `Enter` inicia el modo aprendizaje.
2. **Aprende la consola.** NOVA explica la barra superior, la barra lateral, cada categorÃ­a del panel, la cola de incidentes, la ficha del caso, Registros, la guÃ­a y el cierre, en 19 pasos agrupados en 6 capÃ­tulos (IntroducciÃ³n, El panel, El incidente, InvestigaciÃ³n, ConfiguraciÃ³n y Respuesta y cierre). El reloj no corre mientras el tutorial estÃ¡ abierto; puedes avanzar con **Siguiente**, `â†’` o `Enter`, retroceder con **Anterior**, cambiar de capÃ­tulo desde la etiqueta superior o saltarlo con **Esc**.
3. **Entra al SOC.** La consola abre en **InformaciÃ³n general**. Las reglas corren cada 5 minutos y el registro en vivo muestra la ingesta.
4. **Espera la alarma.** A los pocos segundos una regla dispara: aparece una notificaciÃ³n, el contador de **Incidentes** se enciende y la **GuÃ­a de respuesta** se activa (en aprendizaje). Haz clic en el aviso o en la campana para abrir el incidente.
5. **Haz triaje.** Revisa la regla que lo creÃ³, la severidad, las tÃ¡cticas, las entidades (dispositivo, cuenta, IP, URL, archivo), la cronologÃ­a, las alertas y las **conclusiones principales**. Abrir el incidente ya puntÃºa.
6. **Confirma el alcance en Registros.** La guÃ­a te indica quÃ© tabla mirar (en aprendizaje). Usa una **consulta de ejemplo** o escribe KQL y pulsa **Ejecutar**. AhÃ­ verÃ¡s la baliza de 47 s, el Ã©xito de inicio de sesiÃ³n entre el spray, los archivos `.locked`, las consultas TXT o los tickets Kerberos.
7. **ContÃ©n con SOAR.** Pulsa **Ejecutar playbook** en la guÃ­a o en *Acciones del incidente*. Elige el playbook, escribe o elige el parÃ¡metro (host, cuenta, IP, dominio, regla) y ejecÃºtalo. El diseÃ±ador lÃ³gico muestra el flujo y el resultado.
8. **Subsana la causa raÃ­z.** AÃ­sla y bloquea no basta: aplica la medida de remediaciÃ³n (macros, MFA, parche web, rotaciÃ³n de secretos, gMSA, restricciÃ³n DNSâ€¦).
9. **Cierra el incidente.** Clasifica **Positivo verdadero â€“ actividad sospechosa**, aÃ±ade un comentario y pulsa **Aplicar**. Si faltan medidas, el ataque continÃºa y el incidente **se reabre**.
10. **Siguiente oleada.** Al cerrar, el SIEM sigue trabajando y lanza la siguiente oleada. Al terminar las 6, verÃ¡s el **Informe de turno**: contenidos, MTTR, pistas, reaperturas, activos, puntos y rango.

## La consola

| Vista | QuÃ© contiene |
| --- | --- |
| **InformaciÃ³n general** | KPIs de incidentes, ingesta, reglas activas, cola unificada, automatizaciÃ³n, conectores y registro en vivo |
| **Incidentes** | Cola con severidad, Id. de incidente, tÃ­tulo, alertas, estado y SLA (experto); KPIs de abiertos/nuevos/activos y filtros. Al abrir: panel de detalles, entidades, cronologÃ­a, conclusiones, incidentes similares |
| **Registros** | Tablas de Log Analytics, editor KQL con resaltado, consultas de ejemplo, rango temporal y resultados en tabla |
| **AnÃ¡lisis** | Reglas programadas: consulta KQL, mapeo de entidades, frecuencia e incidentes generados |
| **AutomatizaciÃ³n** | Reglas de automatizaciÃ³n (orden, desencadenador, condiciones, acciones) y playbooks con diseÃ±ador lÃ³gico |
| **BÃºsqueda** | Biblioteca de consultas de caza y marcadores |
| **Conectores de datos** | 9 conectores: Microsoft Defender XDR, Entra ID, AMA, Office 365, Azure Firewall, DNS, Defender for Cloud, MDTI y Syslog/CEF (en advertencia) |
| **Inteligencia sobre amenazas** | Indicadores con confianza y botÃ³n para bloquear el IOC |
| **ConfiguraciÃ³n** | Espacio de trabajo, retenciÃ³n, UEBA, integraciÃ³n con Defender, automatizaciÃ³n, apariencia y modo de juego |

Detalles que tambiÃ©n estÃ¡n simulados: **Investigar** (grafo de entidades), **Registro de actividad**, **Tareas**, comentarios, propietario/estado/severidad del incidente y **SLA** en modo experto.

## Fidelidad con Microsoft Sentinel

La interfaz sigue la consola de **Microsoft Sentinel en el portal de Microsoft Defender**, con dos paletas: oscura (portal de Defender) y clara (portal de Azure). No es una maqueta genÃ©rica:

- **NavegaciÃ³n real:** General (InformaciÃ³n general, Registros), GestiÃ³n de amenazas (Incidentes, BÃºsqueda, Inteligencia sobre amenazas) y ConfiguraciÃ³n (Conectores de datos, AnÃ¡lisis, AutomatizaciÃ³n, ConfiguraciÃ³n).
- **Cola de incidentes:** KPIs de abiertos, nuevos y activos; barra de incidentes abiertos por severidad; filtros de severidad y estado; columnas Severidad, Id. de incidente, TÃ­tulo, Alertas, Estado y Creado; paginaciÃ³n.
- **Detalle del incidente:** panel izquierdo con Severidad, Estado y Propietario, Evidencia (eventos, alertas, marcadores), entidades, tÃ¡cticas y botÃ³n **Investigar**; pestaÃ±as **InformaciÃ³n general** y **Entidades**; **Acciones del incidente**; cronologÃ­a, entidades, conclusiones principales e incidentes similares; botones **Actualizar**, **Registros**, **Tareas** y **Registro de actividad**.
- **Cierre:** la clasificaciÃ³n obligatoria usa los valores reales: positivo verdadero, positivo benigno, falso positivo por lÃ³gica o por datos, e indeterminado.
- **IDs numÃ©ricos** de incidente (653712, 653715â€¦) como en el producto real.
- **Temas:** la paleta clara reproduce el aspecto del portal de Azure (fondo gris, tarjetas blancas, azul #0078d4); la oscura, el modo oscuro del portal de Defender.

El tutorial de NOVA, los modos aprendizaje/experto, el SLA y los activos crÃ­ticos son mecÃ¡nicas del juego, no del producto. Es una recreaciÃ³n educativa: los controles secundarios estÃ¡n abreviados y no se ejecuta nada contra Azure. Referencias: [Investigar incidentes](https://learn.microsoft.com/azure/sentinel/investigate-incidents), [Triaje y cierre de incidentes](https://learn.microsoft.com/azure/sentinel/incident-navigate-triage) y [Sentinel en el portal de Defender](https://learn.microsoft.com/azure/sentinel/microsoft-sentinel-defender-portal).

## Reglas KQL que entiende el simulador

`where`, `project`, `order by` / `sort by`, `take` / `limit`, `summarize` (`count`, `dcount`, `sum`, `avg`, `min`, `max`) `by`, `distinct` y `count`. Operadores: `==`, `!=`, `=~`, `>`, `<`, `>=`, `<=`, `contains`, `has`, `startswith`, `endswith`, `in`, `isempty`, `isnotempty`, `ago()` y `matches regex`. Si una tabla o columna no existe, verÃ¡s un error de semÃ¡ntica como en Registros.

Tablas disponibles: `SecurityAlert`, `SecurityEvent`, `SecurityIncident`, `SigninLogs`, `AuditLogs`, `DeviceProcessEvents`, `DeviceFileEvents`, `DeviceNetworkEvents`, `DeviceLogonEvents`, `EmailEvents`, `CommonSecurityLog`, `DnsEvents`, `ThreatIntelligenceIndicator` y `AzureActivity`.

## Las 6 oleadas

| Incidente | Severidad | QuÃ© verÃ¡s |
| --- | --- | --- |
| `653712` Â· Macro de Office abre canal C2 en WS-042 | Alta | `winword.exe` â†’ PowerShell codificado, baliza cada 47 s a `update-check.ru` |
| `653715` Â· Cifrado masivo y propagaciÃ³n SMB desde FILE-01 | Alta | Archivos `.locked`, `lockbit.exe` y `svc_backup` en SecurityEvent 5145 |
| `653719` Â· Password spray contra VPN SSL con acceso exitoso | Media | Miles de fallos 50126 y un Ãºnico Ã©xito de `a.rios` desde Rusia |
| `653723` Â· SQLi con UNION SELECT en el portal de proveedores | Alta | WAF 942100 en modo detecciÃ³n, respuestas de 12,4 KB |
| `653727` Â· TÃºnel DNS y exfiltraciÃ³n desde DC-01 | Alta | Consultas TXT a `cdn-sync.xyz` y rundll32 sin firma |
| `653731` Â· Kerberoasting y abuso de la cuenta `svc_admin` | Alta | 4769 masivos con RC4 desde la VLAN de invitados |

<details>
  <summary>Soluciones (spoiler)</summary>

  | Incidente | Medidas de contenciÃ³n | RemediaciÃ³n |
  | --- | --- | --- |
  | PHISH | Aislar `WS-042` Â· bloquear `185.220.101.47` / `update-check.ru` | Bloquear macros de Office desde Internet en `NEXO-FINANCE` |
  | RANSOM | Aislar `FILE-01` Â· revocar `svc_backup` | Restaurar desde backup inmutable de `FILE-01` |
  | SPRAY | Bloquear `45.155.205.0/24` Â· revocar `a.rios` | Exigir MFA y smart lockout en el tenant |
  | WEB | Activar WAF 942100 en bloqueo Â· parchear `WEB-DMZ` | Rotar el secreto de `db_app` |
  | DNS | Sinkhole de `cdn-sync.xyz` Â· aislar `DC-01` | Restringir DNS saliente en `DC-01` |
  | KERB | Revocar `svc_admin` Â· rotar `krbtgt` | Migrar `svc_admin` a gMSA |

  Un playbook con el activo equivocado genera una interrupciÃ³n real (por ejemplo, aislar un host sano) y resta un activo crÃ­tico.
</details>

## Controles

| AcciÃ³n | RatÃ³n / tÃ¡ctil | Teclado |
| --- | --- | --- |
| Navegar entre vistas | MenÃº lateral | `1` InformaciÃ³n general Â· `2` Registros Â· `3` Incidentes Â· `4` BÃºsqueda Â· `5` Inteligencia sobre amenazas Â· `6` Conectores de datos Â· `7` AnÃ¡lisis Â· `8` AutomatizaciÃ³n Â· `9` ConfiguraciÃ³n |
| Elegir modo | Tarjetas de la portada | `Enter` = aprendizaje |
| Tutorial de NOVA | Botones **Anterior/Siguiente/Saltar** Â· capÃ­tulo desplegable Â· **Repetir tutorial** en la barra lateral | `â†` `â†’` `Enter`, `Esc` para saltar |
| Cambiar tema | Icono sol/luna Â· ConfiguraciÃ³n | `T` |
| Abrir un incidente | Clic en la fila o en el aviso | â€” |
| Ejecutar una consulta | BotÃ³n **Ejecutar** | `Ctrl+Enter` en el editor |
| Editar la consulta | Clic en el editor | Escribir, `Enter` nueva lÃ­nea, `Esc` salir |
| Desplazar tablas | Rueda o arrastrar | â€” |
| Cerrar ventanas | Clic fuera o `X` | `Esc` |
| Ayuda | BotÃ³n `?` | `?` o `H` |
| Silenciar | â€” | `M` |
| Avanzar en portada / informe | Botones | `Enter` |

Todo funciona con un dedo: las consultas de ejemplo evitan escribir KQL en el mÃ³vil y los playbooks ofrecen los activos del incidente como sugerencias.

## PuntuaciÃ³n

| Concepto | Puntos |
| --- | --- |
| Triaje (abrir el incidente) | +80 |
| Confirmar el alcance en Registros | +120 |
| Cada medida de contenciÃ³n | +150 |
| RemediaciÃ³n de causa raÃ­z | +220 |
| Cierre correcto | +420 |
| Bonus de SLA | Hasta +150 segÃºn el tiempo restante (solo experto) |
| Pista de la guÃ­a | Gratis en aprendizaje Â· no disponible en experto |
| Playbook sin efecto Ãºtil | âˆ’80 y, si causa impacto, âˆ’1 activo |

En **aprendizaje** no hay SLA, empiezas con **5 activos** y las pistas son gratis. En **experto** cada incidente tiene **4 minutos de SLA** y empiezas con **3 activos**: si el SLA vence o un playbook hiere un activo, pierdes uno; al llegar a 0, el informe final es **CONTENCIÃ“N FALLIDA**.

## Aviso

**SimulaciÃ³n educativa.** No se ejecuta ningÃºn comando real, no hay malware y las IP y dominios son ficticios. Los productos y flujos representados (Microsoft Sentinel, Defender XDR, Defender for Endpoint, Entra ID, Azure Firewall, Application Gateway WAF, Azure Backup, Intune, Key Vault, Logic Apps y Active Directory) se usan como referencia del SOC real; las tÃ©cnicas, KQL, entidades, tÃ¡cticas MITRE y playbooks reflejan prÃ¡cticas habituales de un SOC Nivel 1.

## Sobre el proyecto

Hecho con **DSH Game Studio**: Canvas 2D y JavaScript puro, un Ãºnico HTML autocontenido, sin dependencias externas ni telemetrÃ­a. La portada es una ilustraciÃ³n **pixel art original** del escudo Sentinel con radar, alertas y sala SOC.

- Repositorio: https://github.com/alexcornejo1987/JUEGOS-CIBERSEGURIDAD
- EdiciÃ³n local: `export/soc-defender-blue-team.html`
