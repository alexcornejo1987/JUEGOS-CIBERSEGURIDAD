# JUEGOS CIBERSEGURIDAD

Juegos educativos de ciberseguridad, en un solo archivo HTML, que se juegan en el navegador (escritorio o móvil).

**▶️ Jugar ahora:** https://alexcornejo1987.github.io/JUEGOS-CIBERSEGURIDAD/soc-blue-team/

| Juego | Qué enseña | Enlace |
| --- | --- | --- |
| **SOC DEFENDER — Blue Team** | Triaje de alertas y respuesta a incidentes en un SOC Nivel 1 | [Jugar](https://alexcornejo1987.github.io/JUEGOS-CIBERSEGURIDAD/soc-blue-team/) |

---

# SOC DEFENDER — Blue Team

Simulador educativo de **triaje y respuesta** para un analista de SOC. Eres el analista de turno en **NEXO INDUSTRIAL**: el SIEM acaba de encender la cola de alertas y siete incidentes reales intentan abrirse paso en la red.

Cada alerta llega con su origen, sus evidencias, su técnica MITRE ATT&CK y **cuatro comandos posibles**. Solo uno contiene el incidente sin romper el negocio: los otros tres son atajos que apagan el servicio, destruyen evidencia o le hacen el trabajo al atacante.

- **Duración:** 7 alertas, en una sola partida.
- **Sin límite de tiempo:** no hay reloj; cada turno dura lo que tardes en leer la evidencia y decidir.
- **Plataforma:** un HTML autocontenido, sin instalación ni conexión después de cargar.

## Cómo se juega, paso a paso

1. **Portada.** Abre el enlace y verás la ilustración **«Ciberseguridad en Acción»**. Pulsa el botón **JUGAR** de la portada (o `Enter`).
2. **Prepara tus defensas.** JUGAR abre la **tienda del SOC**, donde gastas un presupuesto inicial de **1.000** en EDR, SOAR, cifrado, IAM/MFA, backup, SIEM y hardening de perímetro. Es opcional: puedes empezar sin comprar nada, pero cada control que compres reduce el daño de los errores. El presupuesto **no se recupera**.
3. **Despliega el turno.** Pulsa **[ DESPLEGAR Y COMENZAR ]** (o `Enter`) y empieza la primera alerta.
4. **Lee la alerta.** La consola de la derecha muestra el titular, el origen, el destino, la técnica MITRE, la etapa de la cadena de ataque y tres líneas de evidencia (EDR, proxy, SIEM, DNS…). En el mapa, la **ruta roja** es el camino del ataque y el nodo marcado con **!** es el objetivo.
5. **Decide.** Elige uno de los **4 comandos** con clic/tap o con las teclas `1`–`4`. Tienes que esperar un instante tras cargar la alerta: el juego bloquea la respuesta durante los primeros 0,4 s para que leas.
6. **Aprende del resultado.** Aciertes o falles, el juego te muestra el comando correcto, el análisis forense («por qué») y un consejo práctico. Pulsa **Continuar** (o `Enter`) para pasar a la siguiente alerta.
7. **Termina el turno.** Al contener la séptima alerta verás el **informe de turno**: puntos, aciertos, precisión, mejor racha, nivel, integridad restante y el registro de cada alerta (contenida / brecha / no ejecutada).

## Controles

| Acción | Ratón / pantalla táctil | Teclado |
| --- | --- | --- |
| Elegir un comando | Clic o tap en la tarjeta del comando | `1` `2` `3` `4` |
| Continuar tras el resultado | Botón **Continuar** | `Enter` o `Espacio` |
| Abrir la tienda (portada) | Botón **JUGAR** de la ilustración | `Enter` o `Espacio` |
| Empezar el turno (desde la tienda) | **[ DESPLEGAR Y COMENZAR ]** | `Enter` |
| Cerrar la tienda | Botón `X` | `Esc` |
| Abrir / cerrar la ayuda | Botón **? CÓMO SE JUEGA** (portada) o `?` (en juego) | `?` o `H` |
| Inspeccionar un equipo por dentro | Clic en el nodo del mapa (salvo INTERNET) | — |
| Alternar diagrama / mapa táctico | Botón sobre el mapa | — |
| Silenciar el sonido | — | `M` |
| Cerrar cualquier ventana | Clic fuera / botón | `Esc` |
| Nuevo turno al final | **[ PLANIFICAR NUEVO TURNO ]** | `Enter` |

Todo se juega con un dedo en el móvil: las tarjetas de comando, los botones y los nodos del mapa responden a tap.

## Puntuación

**Acierto**

| Concepto | Valor |
| --- | --- |
| Comando correcto | **+100** puntos |
| Racha | **+20** por cada acierto consecutivo extra (máximo **+100**) |
| Cobertura de controles | Hasta **+50**: SIEM +20, SOAR +15, +20 si algún control comprado aplica a esa alerta |

**Error**

| Concepto | Valor |
| --- | --- |
| Penalización base | **−80** puntos (**−100** si el fallo es en un endpoint sin EDR) |
| Reducción por controles | Hasta **−40** (cifrado en alertas de datos, +10 si algún control aplica) |
| Penalización mínima | **−20** |
| Integridad | **−1**, o **−2** si el endpoint no tiene EDR; **0** si hay backup inmutable en un incidente de ransomware |
| Racha | Se reinicia a 0 |

El marcador nunca baja de 0. La **racha** premia el análisis sostenido: encadenar aciertos vale más que acertar rápido y fallar.

## Integridad: la barra que no puede llegar a 0

Empiezas con **3 puntos de integridad** (el máximo configurable es 6). Cada error resta 1 o 2 según las defensas desplegadas.

- Si llega a **0**, el turno se cierra de inmediato como **CONTENCIÓN FALLIDA**: no juegas las alertas restantes.
- Si sobrevives a las 7 alertas, el informe indica cuántas contuviste. Puedes terminar con brechas y aun así cerrar el turno, pero la nota final baja.

## Defensas que puedes comprar

Presupuesto inicial: **1.000**. Cada compra se aplica de inmediato a la alerta actual y a las siguientes.

| Defensa | Coste | Efecto real |
| --- | --- | --- |
| **EDR · WS-042** | 90 | Descarta una opción errónea y evita el daño doble en ese endpoint |
| **EDR · DB-01** | 90 | Ídem en el servidor SQL |
| **EDR · DC-01** | 90 | Ídem en el controlador de dominio |
| **EDR · FILE-01** | 90 | Ídem en el servidor de archivos |
| **Automatización SOAR** | 220 | +15 puntos por acierto y −10 a la penalización |
| **Cifrado de activos** | 160 | −20 a la penalización en incidentes de datos |
| **IAM / MFA** | 140 | Descarta una opción errónea en alertas de identidad |
| **Backup inmutable** | 180 | Evita perder integridad en ransomware |
| **SIEM avanzado** | 120 | +20 puntos extra por acierto |
| **Hardening de perímetro** | 200 | Descarta una opción errónea en alertas perimetrales |

Con 1.000 de presupuesto no cabe todo: hay que elegir en función de los incidentes que esperas. Un EDR en el endpoint correcto suele ser la compra más rentable, porque convierte un fallo de −2 integridad en 0.

## Las 7 alertas

Cada alerta cubre una técnica distinta del ataque y tiene su propio objetivo en el mapa.

| Código | Severidad | Incidente | Técnica MITRE ATT&CK | Objetivo |
| --- | --- | --- | --- | --- |
| `PHISH-01` | ALTA | Macro maliciosa abre canal C2 en WS-042 | T1566.001 · Spearphishing | WS-042 · Finanzas |
| `RANSOM-02` | CRÍTICA | Cifrado masivo y propagación SMB desde FILE-01 | T1486 · Data Encrypted for Impact | FILE-01 · SMB |
| `AUTH-03` | MEDIA | Fuerza bruta distribuida contra VPN SSL | T1110.003 · Password Spraying | VPN GW · Acceso remoto |
| `WEB-04` | ALTA | SQLi con UNION SELECT en portal de proveedores | T1190 · Exploit Public-Facing App | WEB-DMZ · Portal |
| `DNS-05` | CRÍTICA | Túnel DNS y exfiltración desde DC-01 | T1048.003 · Exfiltration Over DNS | DC-01 · Active Directory |
| `DDOS-06` | ALTA | SYN flood de 12,4 Gbps contra la IP pública | T1498.001 · Direct Network Flood | FIREWALL · Borde WAN |
| `INSIDER-07` | CRÍTICA | Kerberoasting y abuso de cuenta privilegiada | T1558.003 · Kerberoasting | DC-01 · Kerberos |

La **etapa** que muestra la consola (`ETAPA 02/05`) sitúa el incidente en la cadena de ataque: **Recon → Acceso → Ejecución → Movimiento lateral → Exfiltración**.

## El mapa: dos vistas y un simulador dentro de cada equipo

- **Diagrama base:** el esquema SOC ilustrado, útil para ubicarse de un vistazo.
- **Mapa táctico:** la topología lógica (INTERNET → FIREWALL → IPS → CORE SW → servidores), con la ruta del ataque animada.

En ambas vistas puedes **hacer clic en cualquier equipo** (excepto INTERNET) para abrir su **simulador interno**: un desglose del equipo en cuatro etapas (por ejemplo, en el firewall: WAN → REGLAS → NAT → LAN) que muestra dónde se detuvo el ataque y qué está pasando dentro. Si el equipo tiene una defensa comprada, lo verás marcado como activo.

Es material de estudio, no un requisito: puedes jugar las 7 alertas sin abrir ni un equipo.

## Informe final y rangos

Al terminar, el informe evalúa tu **precisión** (aciertos / intentos):

| Precisión | Rango |
| --- | --- |
| 90 % o más | ANALISTA SOC NIVEL 3 · LISTO PARA TURNO REAL |
| 70–89 % | ANALISTA SOC NIVEL 2 · BUEN TRIAGE |
| 50–69 % | ANALISTA SOC NIVEL 1 · REFUERZA PLAYBOOKS |
| Menos de 50 % | TRAINEE · REPASA CONTENCIÓN Y EVIDENCIA |

Incluye también puntos, aciertos sobre 7, mejor racha, nivel alcanzado, integridad restante, inversión en defensas y el registro alerta por alerta.

## Estrategia: cómo se saca un buen turno

1. **Contén antes de apagar.** Aislar con EDR conserva la memoria y la evidencia; reiniciar o apagar la destruye. Es el error más repetido y el juego lo castiga.
2. **Lee la evidencia, no el titular.** El comando correcto suele estar señalado por una línea concreta: una regla de WAF, un SPN repetido, un dominio recién creado, un `.locked` por segundo.
3. **Desconfía de los comandos absolutos.** `block all`, `disable ips`, `lock all users`, `shutdown`, `delete logs`, `pay ransom`: casi siempre son la opción incorrecta, porque resuelven el síntoma y rompen el negocio o la evidencia.
4. **La disponibilidad es seguridad.** En el DDoS, mitigar es filtrar (scrubbing + SYN cookies), no apagar el borde.
5. **La amenaza interna también existe.** Tráfico «interno» no significa tráfico legítimo: el Kerberoasting llega desde la VLAN de invitados.
6. **Invierte donde duele.** Un EDR en un endpoint protege dos puntos de integridad; el backup inmutable neutraliza el peor escenario del ransomware.

## Soluciones (spoiler)

<details>
<summary>Mostrar el comando correcto de cada alerta</summary>

| Alerta | Comando correcto |
| --- | --- |
| `PHISH-01` | `edr contain WS-042 --isolate` |
| `RANSOM-02` | `edr isolate FILE-01 + revoke svc_backup` |
| `AUTH-03` | `fw block 45.155.205.0/24 + enforce mfa` |
| `WEB-04` | `waf block 942100 --virtual-patch` |
| `DNS-05` | `sinkhole cdn-sync.xyz + isolate DC-01` |
| `DDOS-06` | `enable scrubbing + syn-cookies` |
| `INSIDER-07` | `revoke sessions svc_admin + rotate krbtgt` |

La explicación completa de cada una aparece en el juego tras responder, aciertes o falles.

</details>

## Aviso

**Simulación educativa.** No contiene malware real, las IP y dominios son ficticios y ningún comando se ejecuta: todo ocurre dentro del lienzo del juego. Las técnicas, los identificadores MITRE y los playbooks sí reflejan prácticas reales de un SOC Nivel 1.

## Sobre el proyecto

Hecho con **DSH Game Studio**: código en JavaScript puro sobre Canvas 2D, portada ilustrada «Ciberseguridad en Acción», mapa del SOC dibujado para el juego y publicado como un único HTML autocontenido en GitHub Pages, sin dependencias externas ni telemetría.

- Repositorio: https://github.com/alexcornejo1987/JUEGOS-CIBERSEGURIDAD
- Juego: https://alexcornejo1987.github.io/JUEGOS-CIBERSEGURIDAD/soc-blue-team/
