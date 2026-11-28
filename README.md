## ESPECIFICACIÓN TÉCNICA Y OPERATIVA · VERSIÓN 1.1

## Arquitectura de Gobernanza, Particionamiento y Orquestación Operativa sin Fricción (AGPO-SF)

Alternativa Ligera y Escalable de Inteligencia Operativa, Enrutamiento de Datos y Análisis Asistido por IA

Autor: Jean Hernández (github.com/jeanh0) | Enfoque: Arquitectura de Sistemas Operativos, Gobernanza de Datos y Automatización de Procesos

## Índice General

- 1. Presentación de la Problemática y Motivo de esta Arquitectura

- 2. Principios de Diseño y Lógica del Sistema (La Inversión del Flujo Tradicional)

- 3. Topología General y Escalabilidad Multi-Madre con Enrutamiento

- 4. Reglas de Dominio y Gobernanza por Capa de Proceso

- 4.1 Capa 1: Curación y Validación en la Puerta de Entrada

- 4.2 Capa 2: Ingesta Multicanal Normalizada (Formularios + Correo Electrónico)

- 4.3 Capa 3: Bases Madre Especializadas y Concentrador-Enrutador

- 4.4 Capa 4: Particionamiento Activo y Retención por Ventana de Tiempo

- 4.5 Capa 5: Bases Secundarias por Sector/Zona y Vistas Satélite

- 4.6 Capa 6: Motor de Alertas por Umbral y Orquestación de Notificaciones

- 4.7 Capa 7: Capa Analítica y Síntesis Ejecutiva Asistida por IA

- 5. Requerimientos Técnicos y Guía Ejecutable Paso a Paso para Sistemas / TI

- 5.1 Prerrequisitos de Infraestructura y Cuentas

- 5.2 Paso 1: Construcción de Catálogos, Bases Madre y Concentrador-Enrutador

- 5.3 Paso 2: Configuración de Disparadores de Ingesta y Validación

- 5.4 Paso 3: Implementación del Módulo de Archivador Histórico (Cron Job)

- 5.5 Paso 4: Despliegue de Bases Secundarias y Vistas Satélite Segmentadas

- 5.6 Paso 5: Configuración del Motor de Alertas y Corte Ejecutivo con IA

- 6. Cronograma y Tiempos Esperados de Implementación

- 7. Análisis de Costo-Beneficio (Comparativa Financiera y Operativa)

- 8. Matriz de Soluciones ante Fallos Operativos Comunes

- 9. Preguntas Frecuentes Resueltas (FAQ Técnico y Directivo)

- 10. Conclusiones

## 1. Presentación de la Problemática y Motivo de esta Arquitectura

En la operación cotidiana de las organizaciones, existe una confusión recurrente entre visualizar datos y gobernar procesos. Tradicionalmente, cuando una dirección busca visibilidad operativa, recurre de inmediato a herramientas robustas de Business Intelligence (como Power BI), asumiendo que el tablero resolverá la falta de control. Sin embargo, este enfoque suele fracasar por cuatro razones estructurales:


- 1. Basura en la entrada (Falta de curación previa): Si los datos nacen en correos libres, hojas compartidas sin candados o textos abiertos con variantes ortográficas, el 80% del esfuerzo técnico se desperdicia en limpieza posterior (ETL) y mantenimiento de fórmulas complejas.

- 2. Latencia de decisión (Tableros pasivos): Un tablero de BI espera a que un gerente entre, filtre y descubra que un indicador lleva tres días en rojo. No actúa ni notifica por excepción en el momento crítico.

- 3. Saturación y cuellos de botella por volumen: Concentrar todas las operaciones y años de registros históricos en una sola base consultada simultáneamente por decenas o cientos de responsables provoca lentitud, bloqueos de lectura y riesgos de exposición de datos confidenciales entre áreas.

- 4. Costo de licenciamiento y dependencia técnica: Escalar licencias Pro o Premium para cientos de usuarios de consulta y mantener especialistas dedicados únicamente a modificar medidas o columnas encarece la operación y frena la agilidad del negocio.

Motivo de esta arquitectura: El presente documento establece una arquitectura completa de gobernanza, captura controlada, escalabilidad horizontal mediante múltiples bases madre, enrutamiento sectorial y orquestación operativa construida sobre herramientas estándar de productividad en la nube (Google Workspace / Apps Script) acopladas a una capa de razonamiento con Inteligencia Artificial. Su objetivo es demostrar que, cuando el arquitecto del proceso define desde el origen las reglas de dominio, los catálogos cerrados y los umbrales de control, es posible operar con precisión empresarial, velocidad en milisegundos, crecimiento modular sin saturación y análisis ejecutivo automatizado a costo marginal cero.

## 2. Principios de Diseño y Lógica del Sistema

Esta arquitectura invierte el orden tradicional de trabajo: primero se diseña el control lógico del dato; después se estructura el enrutamiento y la automatización; al final se analiza.

- Principio 1 — Gobernanza en el punto de origen: Ningún dato entra a las bases madre sin pasar por catálogos cerrados (listas desplegables), tipado estricto y reglas de validación. Se elimina la limpieza posterior porque se impide el error en la captura.

- Principio 2 — Escalabilidad horizontal por frentes (Multi-Madre + Enrutador): El crecimiento no se resuelve haciendo un archivo gigante, sino dividiendo la recepción en múltiples bases madre por unidad o canal, conectadas a un concentrador que enruta cada registro hacia bases secundarias por sector o zona.

- Principio 3 — Separación entre operación viva e historial: Una base operativa no es una bodega de archivo muerto. Solo los registros activos o dentro de una ventana temporal definida permanecen en memoria activa.

- Principio 4 — Aislamiento por perfil (Segmentación): Ningún usuario operativo consulta directamente las bases madre ni el concentrador. Cada responsable interactúa exclusivamente con la base secundaria de su sector o con su vista satélite individual.


- Principio 5 — Gestión por excepción y análisis con IA: El sistema evalúa cada registro contra los umbrales definidos para disparar alertas al instante, mientras la IA opera sobre datos limpios y consolidados para diagnosticar causas raíz.

## 3. Topología General y Escalabilidad Multi-Madre con Enrutamiento

El flujo de información opera bajo una arquitectura distribuida de ingesta paralela y enrutamiento sectorial compuesta por siete etapas conectadas mediante disparadores (triggers) basados en eventos y tiempo:

```
[FUENTES DE ENTRADA POR FRENTE / CANAL]
├── Frente A (Formularios / Correos) ──► [BASE MADRE 01: OPERACIONES] ──┐
├── Frente B (Formularios / Correos) ──► [BASE MADRE 02: COMERCIAL] ──┼──► [HUB
CONCENTRADOR Y ENRUTADOR]
└── Frente C (Formularios / Correos) ──► [BASE MADRE 03: CALIDAD] ──┘
(Unifica, valida llave y despacha)
│
[ARCHIVADOR HISTÓRICO] [BASES
SECUNDARIAS] [MOTOR DE ALERTAS]
(Mueve registros cerrados/antiguos
(Particionadas por (Evalúa umbrales y
de las bases madre a Histórico)
Sector / Zona / Región) notifica al instante)
│
│ │ │
▼ ▼ │
[VISTAS
SATÉLITE GERENTES] │
(1
Vista aislada x Gerente) │
│ │
[CAPA ANALÍTICA CON IA]
(Corte diario sobre el Hub Consolidado:
causa raíz, anomalías y reporte ejecutivo)
```


## 4. Reglas de Dominio y Gobernanza por Capa de Proceso

Para que el sistema funcione sin intervención manual y sin corrupción de datos, el arquitecto del proceso debe establecer las siguientes reglas de dominio antes de programar:

## 4.1 Capa 1: Curación y Validación en la Puerta de Entrada

- Regla de Catálogos Cerrados: Todo campo categórico (Sector, Zona, Unidad_Negocio, mediante listas desplegables vinculadas a un repositorio maestro de catálogos (CAT_MAESTRO). Queda prohibido el texto libre en campos clasificatorios o de enrutamiento. Tipo_Incidencia, Prioridad, Estatus, ID_Gerente) debe alimentarse exclusivamente

- Regla de Tipado y Rango Numérico: Los campos cuantitativos (Monto, Cantidad, Tiempo_Respuesta, SLA_Objetivo) deben contar con validación numérica estricta y límites mínimos/máximos lógicos para bloquear errores de captura.

- Regla de Identificador Único Inmutable (ID_Registro): Cada transacción recibe al entrar una llave primaria compuesta ([ORIGEN]-[YYYYMMDD]-[SECUENCIAL]), garantizando trazabilidad sin colisiones entre las distintas bases madre.

## 4.2 Capa 2: Ingesta Multicanal Normalizada

- Canal A (Formularios): Conectados directamente a la Base Madre de su unidad correspondiente. La estructura de preguntas replica exactamente el esquema de columnas de destino.

- Canal B (Indexación desde Correo Electrónico): Regla de filtrado mediante etiqueta específica en el servidor de correo (ej. INGESTA_OP, INGESTA_COM) y estructura clave-valor en el cuerpo del mensaje. El script parsea los pares, valida contra CAT_MAESTRO e inserta en la Base Madre correspondiente; si un dato viene fuera de catálogo, lo desvía a CUARENTENA_DATOS y notifica al remitente.

## 4.3 Capa 3: Bases Madre Especializadas y Concentrador-Enrutador

- Regla de Desacople de Captura (2 a N Bases Madre): En lugar de concentrar toda la escritura en un solo archivo, cada frente operativo (o bloque geográfico) escribe en su propia Base Madre (BM_01, BM_02, BM_03... BM_N). Esto divide la carga de escritura y evita cuellos de botella en horas pico.

- Regla del Concentrador-Enrutador (HUB_CENTRAL): Un proceso centralizado extrae periódicamente (o por evento) los registros nuevos o actualizados de cada Base Madre, normaliza su estructura en una tabla consolidada de trabajo y ejecuta la regla de enrutamiento: lee el campo llave (Sector o Zona) y despacha cada fila hacia la Base Secundaria correspondiente.


## 4.4 Capa 4: Particionamiento Activo y Retención por Ventana de Tiempo

- Regla de Ventana Activa: Tanto las Bases Madre como el Concentrador y las Bases Secundarias retienen únicamente registros cuyo Estatus != 'CERRADO' o cuya Timestamp_Cierre esté dentro de los últimos 30 días naturales (parámetro ajustable en CONFIG_SISTEMA).

- Regla de Purga y Traslado: Todo registro que exceda dicha ventana es copiado de forma atómica al repositorio HISTORICO_ANUAL y eliminado de las bases activas tras verificar la integridad del conteo. Así, cada nodo activo mantiene menos de 15,000 filas y responde en milisegundos sin importar cuántos años lleve operando la empresa.

## 4.5 Capa 5: Bases Secundarias por Sector/Zona y Vistas Satélite

- Regla de Distribución Sectorial: El Concentrador-Enrutador alimenta Bases Secundarias divididas por Sector o Zona (ej. SEC_NORTE, SEC_CENTRO, SEC_SUR, SEC_LOGISTICA). Cada dirección regional o sectorial opera sobre su propia base limpia, ligera y aislada.

- Regla de Proyección por Gerente (Vistas Satélite): Dentro de cada sector, los gerentes operativos no entran a la Base Secundaria completa ni al Hub; cada gerente cuenta con su vista satélite (SATELITE_GTE_XXX) filtrada estrictamente por su ID_Gerente, eliminando fugas de información y sobrecarga de consultas.

## 4.6 Capa 6: Motor de Alertas por Umbral y Orquestación de Notificaciones

- Regla de Disparo por Evento: Cuando una Base Madre o el Concentrador evalúa un registro y detecta que rompe un umbral definido en REGLAS_ALERTAS (ej. Semaforo_Estado == 'ROJO' o Valor_Numerico > Limite_Autorizacion), dispara inmediatamente la notificación al gerente responsable y al jefe de sector correspondiente.

- Regla de Idempotencia (Anti-Spam): El sistema verifica Flag_Alerta_Enviada == FALSE antes de enviar cualquier correo y actualiza la bandera a TRUE junto con el Timestamp_Alerta, evitando notificaciones duplicadas.

## 4.7 Capa 7: Capa Analítica y Síntesis Ejecutiva Asistida por IA

- Regla de Corte Programado: A una hora fija diaria (ej. 07:30 AM), la capa de IA lee los indicadores consolidados del HUB_CENTRAL y las desviaciones por Sector.

- Regla de Diagnóstico Estructurado: La IA compara el corte actual contra el promedio móvil de 14 días, identifica qué sectores o bases madre concentran las anomalías, correlaciona causas raíz y redacta el boletín ejecutivo listo para revisión y distribución directiva.

## 5. Requerimientos Técnicos y Guía Ejecutable Paso a Paso para Sistemas / TI

Esta sección especifica los entregables técnicos necesarios para que el departamento de Sistemas o TI implemente la arquitectura de extremo a extremo.


## 5.1 Prerrequisitos de Infraestructura y Cuentas

- Licenciamiento: Cuenta corporativa Google Workspace (Business Starter o superior) para la cuenta de servicio/arquitectura. Los responsables de sector y gerentes solo requieren cuenta estándar con acceso a Drive/Sheets.

- Cuotas de Ejecución (Google Apps Script): Envío de hasta 1,500 correos/día por cuenta Workspace (suficiente para alertas por excepción; para difusión diaria masiva a cientos de destinatarios, enrutar vía grupos de distribución o SMTP corporativo autorizado). Tiempo máximo de 6 minutos por ejecución (mitigado mediante escritura en bloque por arreglos y particionamiento multi-madre).

- Estructura de Carpetas en Drive:

- /00_GOBIERNO_GLOBAL/ (Acceso solo Arquitectura/TI: CAT_MAESTRO, CONFIG_SISTEMA, REGLAS_ALERTAS).

- /01_BASES_MADRE/ (Escritura automatizada por frente: BM_01_OPERACIONES, BM_02_COMERCIAL, BM_03_CALIDAD).

- /02_HUB_ENRUTADOR/ (Acceso restringido: HUB_CENTRAL y LOG_EJECUCION).

- /03_BASES_SECUNDARIAS_SECTOR/ (Una base por sector/zona con permisos por dirección regional).

- /04_SATELITES_GERENTES/ (Vistas individuales filtradas por ID_Gerente).

- /05_HISTORICO_COLD/ (Archivo histórico anual particionado).

## 5.2 Paso 1: Construcción de Catálogos, Bases Madre y Concentrador-Enrutador

- 1. Crear CAT_MAESTRO y CONFIG_SISTEMA: Definir las tablas de referencia (RNG_SECTORES, RNG_ZONAS, RNG_GERENTES, RNG_CATEGORIAS, RNG_SLAS) y el mapa de enrutamiento (Sector -> ID_Archivo_Base_Secundaria). Registrar en CONFIG_SISTEMA los IDs de todas las Bases Madre (BM_01 a BM_N), el ID del HUB_CENTRAL, DIAS_RETENCION = 30 y los IDs de las Bases Secundarias.

- 2. Crear las Bases Madre (BM_01 ... BM_N): Todas comparten exactamente el mismo encabezado estándar (Columnas A:P) para permitir consolidación directa sin mapeos complejos. Implementar ARRAYFORMULA en la fila 2 para calcular automáticamente Tiempo_Transcurrido, SLA_Limite y Semaforo_Estado:

- =ARRAYFORMULA(SI(A2:A=""; ""; SI(M2:M="CERRADO"; "CERRADO"; SI((AHORA()-B2:B)*24 > BUSCARV(F2:F; CAT_MAESTRO!D:E; 2; FALSO); "ROJO"; "VERDE"))))

- 3. Configurar el Script Concentrador-Enrutador (consolidarYEnrutarDatos): Programar ejecución cada 10 o 15 minutos (o por disparador de cambio). El script lee los IDs de las Bases Madre desde CONFIG_SISTEMA, extrae en memoria (getValues()) los registros nuevos o modificados desde Ultima_Sincronizacion, escribe el bloque consolidado en HUB_CENTRAL validando ID_Registro para evitar duplicados, y agrupa las filas por Sector/Zona para escribir cada subconjunto en su Base Secundaria mediante actualización por lotes (setValues()).


## 5.3 Paso 2: Configuración de Disparadores de Ingesta y Validación

- 1. Formularios de Captura: Vincular cada formulario de unidad operativa a su respectiva Base Madre (BM_01, BM_02, etc.). Sincronizar sus listas desplegables semanalmente desde CAT_MAESTRO.

- 2. Script de Indexación de Correo (ingestarCorreosPorFrente): Ejecutar mediante trigger cada 5 minutos. Lee hilos con etiquetas asignadas por frente (label:INGESTA_BM01, label:INGESTA_BM02), extrae pares clave-valor mediante expresiones regulares, valida cada campo contra CAT_MAESTRO e inserta en la Base Madre correspondiente. Los mensajes con valores fuera de catálogo se envían a CUARENTENA_DATOS y devuelven acuse de error al remitente.

## 5.4 Paso 3: Implementación del Módulo de Archivador Histórico (Cron Job)

- 1. Crear función archivarRegistrosGlobales() asociada a un trigger semanal (domingos 02:00 AM).

- 2. Recorrer cada Base Madre (BM_01 ... BM_N), el HUB_CENTRAL y cada Base Secundaria, filtrando en memoria los registros con Estatus == 'CERRADO' y antigüedad mayor a DIAS_RETENCION. Copiar las filas cerradas desde el HUB_CENTRAL hacia HISTORICO_ANUAL (verificando conteo exacto), purgar las filas archivadas de las bases activas en una sola operación de escritura por archivo y registrar métricas en LOG_EJECUCION.

## 5.5 Paso 4: Despliegue de Bases Secundarias y Vistas Satélite Segmentadas

- 1. Bases Secundarias por Sector: Cada Base Secundaria recibe directamente las filas enrutadas desde el HUB_CENTRAL pertenecientes a su sector, incluyendo indicadores locales y tablas dinámicas de control regional.

- 2. Generación automatizada de Vistas Satélite (desplegarSatelitesGerentes): El script lee la tabla de gerentes en CAT_MAESTRO, identifica a qué Base Secundaria pertenece cada gerente, clona PLANTILLA_SATELITE en /04_SATELITES_GERENTES/, asigna permisos de visualización exclusivamente al correo corporativo de cada gerente e inyecta la consulta filtrada apuntando únicamente a la Base Secundaria de su sector:

=QUERY(IMPORTRANGE("URL_BASE_SECUNDARIA_SECTOR"; "DATA_SECTOR!A1:P"); "SELECT Col1, Col2, Col4, Col5, Col6, Col8, Col11, Col13 WHERE Col4 = '" & B1 & "' ORDER BY Col2 DESC"; 1)

## 5.6 Paso 5: Configuración del Motor de Alertas y Corte Ejecutivo con IA

- 1. Motor de Alertas (evaluarUmbralesYAlertar): Ejecutado tras cada ciclo de consolidación en el HUB_CENTRAL con bloqueo de concurrencia (LockService.getScriptLock()). Filtra registros con Semaforo_Estado == 'ROJO' y Flag_Alerta_Enviada == FALSE, envía correo al gerente responsable y al líder de sector con el ID_Registro y enlace a su vista, y actualiza Flag_Alerta_Enviada = TRUE.


- 2. Capa Analítica de IA (Corte Ejecutivo Diario): Acción programada diaria a las 07:30 AM conectada a la pestaña de métricas consolidadas del HUB_CENTRAL. Genera el resumen comparativo entre sectores y bases madre, detecta cuellos de botella emergentes y entrega el boletín ejecutivo listo para distribución directiva.

## 6. Cronograma y Tiempos Esperados de Implementación

El despliegue completo desde cero hasta operación estabilizada requiere 3 semanas (15 días hábiles), sin detener la operación vigente:

|   |   | Responsable |   |
| --- | --- | --- | --- |
| Fase | Entregables Clave | Principal | Duración |
| Fase 1: Arquitectura y | Definición de reglas de dominio, catálogos | Arquitecto de | 3 días |
| Gobernanza | cerrados, mapa de enrutamiento sectorial, | Procesos / Líder | hábiles |
|   | matriz de SLAs y esquema estándar de | Operativo |   |
|   | columnas. |   |   |
| Fase 2: Bases Madre y | Construcción de CAT_MAESTRO, Bases | Ingeniería / TI / | 4 días |
| Hub Enrutador | Madre (BM_01..N), HUB_CENTRAL, script | Automatización | hábiles |
|   | de consolidación/enrutamiento y formularios. |   |   |
| Fase 3: Bases | Despliegue de Bases Secundarias por sector, | Ingeniería / TI | 3 días |
| Secundarias y | script generador de vistas satélite por |   | hábiles |
| Satélites | gerente, permisos y archivador histórico. |   |   |
| Fase 4: Alertas, | Simulación multi-base (15,000 registros), | Arquitectura + TI + | 3 días |
| Pruebas de Estrés e IA | validación de enrutamiento, calibración de | Usuarios Piloto | hábiles |
|   | alertas anti-spam y prompt ejecutivo de IA. |   |   |
| Fase 5: Salida en Vivo | Capacitación breve a responsables de sector | Operación + TI | 2 días |
| (Go-Live) | y gerentes (15 min) y arranque oficial con |   | hábiles |
|   | monitoreo de LOG_EJECUCION. |   |   |

## 7. Análisis de Costo-Beneficio

Comparativa proyectada para una operación escalable de 200+ gerentes, múltiples frentes de captura y un flujo de 3,000 a 15,000 registros mensuales:

|   | Enfoque Tradicional (BI | Arquitectura AGPO-SF Multi- |   |
| --- | --- | --- | --- |
| Dimensión | Robusto + Data | Madre (Workspace + Scripts | Impacto / Beneficio |
|   | Warehouse) | + IA) |   |
| Licenciamiento | 200+ licencias BI Pro (~$10– | $0 USD adicionales (utiliza | Ahorro del 100% en |
| Anual | $14 USD/mes c/u) + costos | cuentas Google Workspace | licencias de |
|   | de servidor/ETL = $25,000 a | existentes en la organización). | visualización e |
|   | $40,000 USD/año. |   | infraestructura extra. |
| Escalabilidad y | Requiere redimensionar | Crece horizontalmente | Escalabilidad modular |
| Rendimiento | capacidad de servidor o | agregando nuevas Bases | sin costos marginales |
|   | pagar licencias Premium | Madre o Bases Secundarias | por usuario. |
|   | cuando crece el volumen de | por sector sin degradar |   |
|   | consultas. | velocidad. |   |


|   | Enfoque Tradicional (BI | Arquitectura AGPO-SF Multi- |   |
| --- | --- | --- | --- |
| Dimensión | Robusto + Data | Madre (Workspace + Scripts | Impacto / Beneficio |
|   | Warehouse) | + IA) |   |
| Tiempo de | 10 a 18 semanas (modelado, | 3 semanas (15 días hábiles) | Reducción del 75% en |
| Implementación | tuberías ETL, seguridad RLS, | de principio a fin. | tiempo de puesta en |
|   | diseño visual). |   | marcha. |
| Mantenimiento | Dependencia constante de | Altas de nuevos sectores, | Autonomía operativa |
| Técnico | especialistas BI/SQL para | gerentes o umbrales se | sin cuellos de botella en |
|   | modificar reglas, sectores o | gestionan editando filas en | TI. |
|   | métricas. | CAT_MAESTRO. |   |
| Calidad del Dato | Limpieza reactiva posterior; | Curación preventiva en captura | Reducción >85% en |
| y Acción | consulta pasiva de tableros. | + enrutamiento automático + | retrabajo y detección |
|   |   | alertas instantáneas + | inmediata de desvíos. |
|   |   | diagnóstico diario por IA. |   |

## 8. Matriz de Soluciones ante Fallos Operativos Comunes

| Riesgo / Fallo Potencial Causa Raíz Técnica |   | Solución Implementada en la Arquitectura |
| --- | --- | --- |
| Saturación por | Concentrar toda la captura y | Arquitectura Multi-Madre + Hub Enrutador: |
| crecimiento del negocio | consultas de la empresa en un | Se dividen las entradas en múltiples Bases |
|   | único archivo centralizado. | Madre por frente y se reparte la carga hacia |
|   |   | Bases Secundarias por sector o zona. |
| Lentitud por | Mantener meses o años de | Particionamiento por ventana móvil: El |
| acumulación histórica | registros cerrados dentro de las | archivador semanal purga los registros |
|   | hojas operativas activas. | cerrados fuera de ventana hacia |
|   |   | HISTORICO_ANUAL, manteniendo cada |
|   |   | nodo ligero. |
| Sobrecarga de | Apuntar 200 o más vistas satélite | Cada vista satélite consulta únicamente la |
| consultas simultáneas | hacia una sola hoja central. | Base Secundaria de su sector (ya filtrada y |
| (IMPORTRANGE) |   | ligera) o recibe actualización push |
|   |   | programada desde el concentrador. |
| Tormenta de correos | Disparadores sin control de estado | Bandera de idempotencia |
| (Spam de alertas) | ante ediciones repetidas en una | (Flag_Alerta_Enviada) + bloqueo de |
|   | misma fila. | concurrencia (LockService) para emitir |
|   |   | exactamente 1 alerta por desviación. |
| Fuga o alteración de | Permisos compartidos sobre bases | Aislamiento estricto por capas: captura |
| datos entre áreas | generales o edición libre de | controlada por formularios/correo, bases |
|   | fórmulas. | madre/hub cerrados y vistas de solo lectura |
|   |   | filtradas por ID_Gerente. |

## 9. Preguntas Frecuentes Resueltas (FAQ Técnico y Directivo)

## 1. ¿Qué pasa si el negocio crece al doble o abre nuevas regiones/unidades?


La arquitectura está diseñada precisamente para absorber ese crecimiento sin colapsar. Basta con dar de alta una nueva Base Madre para el nuevo frente de captura, registrar las nuevas zonas en CAT_MAESTRO para que el Concentrador-Enrutador cree y alimente sus Bases Secundarias correspondientes, y ejecutar el script generador de vistas satélite para los nuevos gerentes. Ningún archivo existente absorbe el peso extra de las nuevas unidades.

## 2. ¿Esta arquitectura reemplaza por completo a Power BI o bases SQL en cualquier escenario?

No. En operaciones de altísima frecuencia transaccional (millones de eventos diarios como banca minorista masiva, e-commerce de gran escala o telemetría industrial en tiempo real), un motor SQL dedicado y un BI empresarial siguen siendo el estándar adecuado. Esta arquitectura es la solución óptima para operaciones administrativas, logísticas, comerciales, de calidad, soporte y seguimiento gerencial con flujos de cientos a decenas de miles de registros mensuales donde se busca velocidad, gobernanza y costo marginal cero.

## 3. ¿Cómo se evita que se dupliquen registros al consolidar varias Bases Madre en el Concentrador?

Cada Base Madre asigna un prefijo único en el ID_Registro (ej. OP-20261128-001, COM- 20261128-001) y el HUB_CENTRAL valida contra un índice en memoria de IDs ya procesados antes de insertar o actualizar filas, garantizando integridad referencial exacta.

## 4. ¿Qué ocurre si un correo de ingesta llega con un sector o categoría mal escritos?

El script de ingesta valida todos los campos contra CAT_MAESTRO antes de escribir en la Base Madre. Si un dato no coincide con el catálogo cerrado, el registro no contamina la operación: se desvía a la pestaña CUARENTENA_DATOS y el sistema responde automáticamente al remitente indicando el campo exacto que debe corregir.

## 5. ¿Dónde reside el control humano y directivo en este modelo?

El control humano gobierna los dos extremos de valor: en el diseño de las reglas de dominio (definir catálogos, enrutamiento sectorial, SLAs y umbrales de alerta) y en la toma de decisiones estratégicas a partir del diagnóstico diario que entrega la IA. Se automatiza la captura, la distribución y la vigilancia operativa, no el criterio del negocio.

## 10. Conclusiones

La escalabilidad y confiabilidad de un sistema de información operativo no dependen de comprar la herramienta de visualización más costosa del mercado, sino de diseñar una topología de datos gobernada desde el origen. Un tablero sofisticado alimentado con datos sin curar únicamente acelera la difusión de diagnósticos erróneos; por el contrario, una arquitectura basada en catálogos cerrados, múltiples bases madre especializadas, enrutamiento sectorial y particionamiento por ventana de tiempo permite crecer de forma ordenada, rápida y auditable sin degradar el rendimiento.

Al integrar sobre esta base limpia un motor de alertas por excepción y una capa analítica asistida por Inteligencia Artificial, las organizaciones transforman herramientas cotidianas en un sistema nervioso operativo capaz de vigilar procesos en tiempo real, aislar responsabilidades por zona y entregar diagnósticos ejecutivos accionables cada mañana.
