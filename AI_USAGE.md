# AI_USAGE.md · Registro de uso de IA

> Este archivo documenta el **origen** del trabajo: qué hizo la IA, qué hizo la persona y cómo se verificó. Se completa en cada laboratorio. En las revisiones y en la defensa final se puede preguntar por cualquier entrada. El formato es un criterio del programa.

## Cuándo registrar

**Se registra cuando hubo una decisión, no cuando hubo un autocompletado.**

Se registra si:
- El pedido se reescribió tres veces o más hasta obtener el resultado
- La salida no funcionó al primer intento y hubo que depurarla
- Se aceptó un diseño que la persona no había pensado antes
- Se **rechazó** una sugerencia (por seguridad, rendimiento o corrección)
- La IA **inventó** algo (librería, función, dato) y se detectó
- Un agente modificó varios archivos o ejecutó comandos
- Se usó IA para diagnosticar un error

No hace falta registrar el autocompletado de un `import`, de un nombre de variable o de un bloque que la persona iba a escribir de todos modos.

> **Regla práctica:** si dentro de tres meses no se va a recordar por qué el código quedó así, se registra.

## Niveles de autonomía

Se usan los cinco niveles de Feng, McDonald y Zhang (2025), definidos por el rol de la persona frente al agente: **1 operador** (la persona planifica y ejecuta; la IA sugiere a pedido) · **2 colaborador** (trabajo compartido; la persona puede tomar el control) · **3 consultor** (el agente planifica y ejecuta; la persona orienta en momentos clave) · **4 aprobador** (el agente trabaja solo; la persona destraba bloqueos y aprueba acciones importantes) · **5 observador** (la persona solo revisa el registro o detiene al agente).

Fuente: Feng, K. J. K., McDonald, D. W. y Zhang, A. X. (2025). *Levels of Autonomy for AI Agents*. arXiv:2506.12469. Preprint sin revisión por pares.

---

## Entradas

### Entrada 000 · Lab 0 · Onboarding

| Campo | Detalle |
|---|---|
| Fecha | 2026-11-01 |
| Herramienta | Claude (chat en claude.ai) |
| Nivel de autonomía | 1 operador |
| Para qué se usó | Para preparar mi entorno de desarrollo en Windows: instalar VS Code y uv, clonar mi repositorio, instalar las dependencias y verificar que todo funcione. También para entender qué trae el repositorio de la plantilla. |
| Qué hizo la IA | Me indicó los comandos paso a paso y me ayudó a entender los mensajes de error. También revisó el repositorio en modo lectura y me explicó qué contiene. Cuando le pregunté si podía usar la rama develop, me confirmó que era posible. |
| Qué hubo que corregir o rehacer | Una parte. La IA había supuesto que mi computadora era una Dell con 8 GB; lo verifiqué con un comando y era una ASUS con 16 GB. |
| Cómo se verificó | Ejecuté yo cada comando. Las 37 pruebas pasaron, ruff no marcó errores y la API abrió en /docs. |
| Qué decisión fue propia | Crear la rama develop y, después de leer el README de la profe, volver a trabajar desde main en la rama feature/m0-onboarding, como ella pide. Elegir yo el objetivo de la sección Autor/a del README, entre varias opciones que la IA propuso. |
| Commit o PR | PR #1 (feature/m0-onboarding hacia main), commit db796bd |

### Entrada 001 · Lab 1 · Ejercitario «¿Cuánto le delego al agente?»

| Campo | Detalle |
|---|---|
| Fecha | 2026-11-19 |
| Herramienta | Claude (chat en claude.ai) |
| Nivel de autonomía | 1 operador |
| Para qué se usó | Para entender el ejercitario, elegir la tarea (LegacyPay) y diseñar una política de permisos para un agente. También para escribir .vscode/settings.json, agregar mis comandos a la prueba y correrla, y para resumir las lecturas de la clase. |
| Qué hizo la IA | Me propuso la tabla de la tarea (LegacyPay, nivel 4 aprobador) y la tabla de cinco acciones. Me dio los comandos paso a paso, me explicó qué comprueba el archivo de prueba y resumió las lecturas de Feng y de Anthropic. No pudo leer el ensayo de Osmani. |
| Qué hubo que corregir o rehacer | Poco. La IA supuso que AI_USAGE.md estaba en la rama nueva; solo estaba en feature/m0-onboarding y hubo que traerlo. |
| Cómo se verificó | Ejecuté yo cada comando. La prueba de la política pasó (7 pasaron, 6 saltadas) y falló a propósito cuando cambié "git push" a true. ruff pasó y las 44 pruebas pasaron con 100 % de cobertura. |
| Qué decisión fue propia | Aprobar LegacyPay como tarea y el nivel 4. Aceptar las cinco acciones de la política y agregar a la prueba git push, uv lock y uv remove requests. |
| Commit o PR | (se completa al abrir el PR) |

**Mi hipótesis antes de pedir:** Esperaba que bastara con escribir las reglas en settings.json para que quedaran cumplidas.
**Una cosa que el agente no verificó:** Que las reglas se respeten en Autopilot o Allow all, y que se pueda bloquear la lectura de archivos con claves (.env). Las reglas de VS Code solo permiten o piden aprobación, y la prueba solo comprueba que estén escritas.
**Decisiones y supuestos del agente que acepté:** Que LegacyPay con nivel 4 era una buena tarea. Que las reglas de terminal alcanzan para las cinco acciones, aunque la de .env necesita un sandbox u otro control.

### Entrada 002 · Lab 1 · La misma tarea en tres configuraciones de modelo

| Campo | Detalle |
|---|---|
| Fecha | 2026-11-22 |
| Herramienta | Claude (chat en claude.ai) y OpenRouter (modelos gratuitos) |
| Nivel de autonomía | 1 operador |
| Para qué se usó | Para entender la consigna, preparar la rama, correr las tres configuraciones (nube-chico, nube-grande y cascada), interpretar los resultados y redactar DECISION.md. |
| Qué hizo la IA | Me dio los comandos uno por uno, explicó los errores 429, propuso modelos gratuitos alternativos, eligió dos reclamos para el análisis (R07 y R20) y redactó el borrador de DECISION.md con la regla de ruteo. |
| Qué hubo que corregir o rehacer | Al principio la IA dijo que el límite de crédito de OpenRouter era opcional, pero el campo era obligatorio. También hubo que repetir la corrida del modelo chico varias veces porque el servidor gratuito estaba saturado (error 429); funcionó al día siguiente. |
| Cómo se verificó | Ejecuté yo cada comando. Los tres CSV dieron 20/20 aciertos. Comparé la tabla y el gráfico (grafico.svg) con lo escrito en DECISION.md. Revisé las filas con confianza "baja" en nube-chico.csv. |
| Qué decisión fue propia | Aceptar nube-grande directo como opción principal, exigir revisión humana en los casos de sospecha de fraude, y no enviar datos reales de clientes a modelos gratuitos. |
| Commit o PR | PR #3 (lab1/comparar-modelos hacia main), commit 2f0069a |

**Mi hipótesis antes de pedir:** Pensé que el modelo grande iba a gastar menos tokens que el chico, porque ya lo habíamos visto en la clase. Se confirmó: usó 5.914 tokens contra 15.593 del modelo chico, y los dos acertaron 20 de 20.
**Una cosa que el agente no verificó:** Que la confianza "alta" del modelo sea fiable. Con 20 reclamos no hubo ningún error con confianza alta, pero eso no prueba que no pueda ocurrir.
**Decisiones y supuestos del agente que acepté:** Que la cascada, tal como está armada, gasta más que cualquiera de los dos modelos por separado en esta prueba. Que los modelos gratuitos pueden registrar los textos y por eso no se deben enviar datos reales.

### Entrada 003 · Lab 2 · Ejercitario «¿Qué tiene que pasar con un reembolso parcial?»

| Campo | Detalle |
|---|---|
| Fecha | 2026-11-27 |
| Herramienta | Claude (chat en claude.ai) para guiarme; Copilot en modo Ask (VS Code) para la prueba del pez de colores |
| Nivel de autonomía | 1 operador |
| Para qué se usó | Para entender el ejercitario, escribir los criterios del reembolso parcial (EARS y dado-cuando-entonces), armar la prueba pendiente y hacer la prueba del pez de colores. |
| Qué hizo la IA | Me explicó los patrones EARS y revisó mis tres requisitos; propuso nuevas versiones del 1 y del 3. También redactó los dos escenarios, la métrica de resultado, el guardrail y las tres preguntas abiertas, y me dio el código de la prueba nueva. Escribí yo los tres requisitos originales y mi hipótesis. |
| Qué hubo que corregir o rehacer | Pegué el código en Git Bash por error (lo cancelé con Ctrl+C antes de que corriera). Ruff encontró una línea final faltante y se corrigió con --fix. El título «Preguntas abiertas» estaba duplicado. |
| Cómo se verificó | Corrí yo cada comando: ruff pasó y las pruebas dieron 2 xfailed. La prueba del pez de colores se hizo en una sesión nueva de Copilot, en modo Ask, con solo el archivo de criterios. |
| Qué decisión fue propia | Mi hipótesis, pasar el caso de la disputa a pregunta abierta, y aceptar los tres cambios a los criterios después de la prueba. |
| Commit o PR | Rama m2/criterios-reembolso (sin PR, como pide la consigna) |

**Mi hipótesis antes de pedir:** Creo que el agente va a inventar reglas de límite que nadie le dio: un plazo para pedir el reembolso, qué datos del cliente usar o mostrar, y el monto exacto que se devuelve dentro de los límites de la empresa. Lo va a hacer porque, si no le digo la regla, rellena el vacío con lo que le parece razonable.
**Una cosa que el agente no verificó (o que entendió distinto):** No sabía qué hacer con montos en cero o negativos, ni con la moneda, ni qué reembolsos cuentan para el saldo. Además entendió «procesar», «aprobar» y «devolver» como cosas distintas.
**Cuántas diferencias hubo y qué se cambió en los criterios por eso:** Hubo 7 diferencias: 5 por faltantes de la spec, 1 supuesto que agregó el modelo (pedidos simultáneos y reintentos) y 1 contexto que no se le dio (rutas y firmas). Cambié tres cosas: el requisito 1 pide un monto mayor que cero, usé siempre «devolver», y precisé el guardrail (número completo de la tarjeta y código de seguridad).
**Control de interpretación:** La sesión nueva reduce el historial visible, pero no garantiza que Copilot no tuviera instrucciones globales o acceso implícito al repositorio. Por eso clasifiqué las 7 diferencias antes de corregir, pero no las doy por defectos demostrados de la spec.

## Entrada 004 · Repaso M2 · Spec Kit (reembolsos parciales)

| Campo | Detalle |
|---|---|
| Fecha | 2026-12-02 |
| Herramienta | Spec Kit 1.4.7 con GitHub Copilot (modo Agent); Claude (chat) como guía |
| Nivel de autonomía | Copilot en modo Agent con permisos manuales: aprobé cada script una vez; rechacé un borrado de carpeta |
| Para qué se usó | Instalar Spec Kit, crear la constitución y generar la primera especificación de reembolsos parciales; después, una prueba adicional sin mis criterios |
| Qué hizo la IA | Propuso una constitución (TDD «no negociable», gobernanza) y generó dos specs (001 y 002) con su checklist |
| Qué hubo que corregir o rehacer | Mis 3 preguntas abiertas se volvieron supuestos; faltó AMOUNT_EXCEEDS_BALANCE; inventó la meta del 95 % de usuarios (SC-004). Repetí el pedido para la prueba sin criterios |
| Cómo se verificó | Leí ambos specs, comparé con mi archivo de criterios, busqué con grep marcadores y metas inventadas, y confirmé con diff que el spec 001 no cambió |
| Qué decisión fue propia | Tratar la constitución como [PROPUESTA IA], sin aprobarla todavía, no permitir el borrado de la carpeta, y no hacer merge |
| Commit o PR | Rama m2/speckit-reembolso, sin PR |

**Mi hipótesis antes de pedir:** Sin mis criterios, el agente inventará reglas y casi no hará preguntas.
**Qué se cumplió:** Sí. En el spec 002 no hizo ninguna pregunta ni dejó [NEEDS CLARIFICATION]; decidió solo que las solicitudes pendientes no reducen el saldo y que la elegibilidad ya se valida.
**Una cosa que el agente no respetó:** Le pedí no leer docs/ ni specs/, y leyó mi primer spec igual. Por eso la prueba no fue 100 % limpia.
**Decisiones y supuestos del agente que acepté:** Que la constitución generada (con TDD «no negociable» y reglas de gobernanza) sirva como punto de partida, pero marcada como [PROPUESTA IA] hasta que yo la apruebe. Que la spec 001 sirva de base para `/speckit-clarify`, sabiendo que mis preguntas abiertas quedaron como supuestos y que la meta del 95 % (SC-004) la inventó el agente.

## Entrada 005 · M2 clase 2 · AGENTS.md de LegacyPay

| Campo | Detalle |
|---|---|
| Fecha | 2026-12-08 |
| Herramienta | Claude (chat) como guía; GitHub Copilot en modo Ask (solo para comprobar) |
| Nivel de autonomía | Claude dio un borrador y yo lo pegué y lo revisé; Copilot respondió preguntas sin modificar archivos |
| Para qué se usó | Crear AGENTS.md, probar sus comandos y comprobar si Copilot lo encuentra |
| Qué hizo la IA | Claude clasificó las 8 instrucciones del Paso 2 y redactó un borrador de 21 líneas con los comandos del README y las reglas de la lectura. Copilot contestó dos preguntas de prueba |
| Qué hubo que corregir o rehacer | Mi primera pregunta a Copilot fue en modo Agent y no mostró referencias; la repetí en modo Ask con una pregunta que solo AGENTS.md podía responder |
| Cómo se verificó | Corrí los 4 comandos uno por uno: sync sin errores, pytest 37 pasaron y 2 pendientes (xfailed), ruff All checks passed, mypy sin problemas en 3 archivos. Medí el archivo: 21 líneas, 771 bytes. Copilot en modo Ask respondió «Según AGENTS.md» |
| Qué decisión fue propia | Aprobé borrar la carpeta vacía specs/001-partial-refunds; dejé fuera del archivo el ancho de línea porque Ruff ya lo controla (lo comprobé en pyproject.toml); marqué docs/adr/ como planificado |
| Commit o PR | Rama m2/speckit-reembolso, sin PR |

**Limitación:** El borrador no lo escribí desde cero a mano: lo redactó Claude y yo lo revisé. En Copilot no vi la sección References; dijo «Completed 2 steps», así que pudo abrir el archivo con una herramienta en vez de recibirlo desde el inicio.

**Pregunta de cierre (¿qué línea convertir en prueba?):** La línea «Montos de dinero con `Decimal`, nunca `float`». El agente puede olvidarla o no leerla, y con `float` los reembolsos pueden tener errores de centavos. Una prueba que verifique que los montos sean `Decimal` falla apenas alguien use `float`, aunque el agente no haya leído el AGENTS.md. (Respuesta propuesta por Claude; la revisé y la acepto.)

## Entrada 006 · M2 clase 2 · Reto plus: skill criterio-a-prueba

| Campo | Detalle |
|---|---|
| Fecha | 2026-12-08 |
| Herramienta | Claude (chat) como guía; GitHub Copilot en modo Ask, con Auto/Balance (modelo mostrado: MAI Code 2 Flash) |
| Nivel de autonomía | Claude redactó la skill y sus ajustes; yo pegué, probé y repetí; Copilot solo respondió y no modificó archivos (git status vacío) |
| Para qué se usó | Crear la skill `.github/skills/criterio-a-prueba/` y probarla con y sin ella en 3 tareas de reembolsos |
| Qué hizo la IA | Claude propuso la skill, las 3 tareas, una lista de 8 puntos y calificó las respuestas; Copilot escribió una prueba pendiente por sesión |
| Qué hubo que corregir o rehacer | La v1 falló en la tarea B (Copilot no escribió código). Ajusté el paso 6 (en una aprobación verificar solo `aprobado`, sin inventar claves) y el paso 7 (escribir el comando de pytest si no puede ejecutarlo) y repetí A, B y C con la v2 |
| Cómo se verificó | 9 pruebas en sesiones nuevas, modo Ask, sin nombrar la skill. Puntaje sobre 8 por prueba: sin skill 6/6/6 = 18; skill v1 7/3/7 = 17; skill v2 7/8/8 = 23 de 24. Copilot cargó la skill solo en las 6 pruebas con skill |
| Qué decisión fue propia | Mover la skill fuera de `.github/skills/` para probar sin ella y devolverla después; pedir repetir A y C con la v2 para comparar parejo |
| Commit o PR | Rama m2/speckit-reembolso, sin PR |

**Limitaciones:** Una sola prueba por tarea y versión, así que es una pista y no una prueba firme. La lista de 8 puntos la armó Claude y las respuestas las calificó él, no una persona ni un criterio independiente. En modo Auto el modelo pudo variar. El comando de pytest apareció en 2 de 3 pruebas con la v2. Con la v2, las pruebas de aprobación (B y C) solo verifican `aprobado`, no los montos del escenario, porque mi spec no define cómo se llaman el monto devuelto y el saldo restante: queda pendiente decidirlo en la spec.

<!-- Copiar el bloque de la entrada para cada nueva (001, 002…) -->

---

## Resumen por laboratorio

Al cerrar cada laboratorio se completa una fila. Al final del programa, cada participante tiene sus propios números de **autonomía** y **retrabajo**, dos métricas que aparecen en descripciones de puestos de equipos que trabajan con agentes (revisadas por el programa en 2026, uso interno).

| Lab | Entradas | Nivel más usado | Parte hecha por el agente (aprox. %) | Parte que hubo que rehacer (aprox. %) |
|---|---|---|---|---|
| Lab 0 | 1 | 1 operador | ~30% | ~10% |
| Lab 1 | 2 | 1 operador | ~40% | ~10% |
| Lab 2 | | | | |
| Lab 3 | | | | |
| Lab 4 | | | | |

