---
name: indice
description: "Índice de los 20 formularios de Alquileres y desahucios — Demandas y solicitudes III. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Alquileres y desahucios — Demandas y solicitudes III: índice de formularios

> Plugin `formularios-alquileres-y-desahucios-demandas-3` · 20 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los arrendamientos urbanos y rústicos: contratos de vivienda y de local, cesión y subarriendo, actualización de renta, obras, fianza, requerimientos y burofaxes, desahucio por impago, por expiración del plazo y por precario, y reclamación de rentas.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-alquileres-y-desahucios-demandas-3:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-alquileres-y-desahucios`: Demandas y solicitudes I
- `formularios-alquileres-y-desahucios-demandas-2`: Demandas y solicitudes II
- `formularios-alquileres-y-desahucios-contestaciones-y-tramite`: Contestaciones y oposiciones y Escritos de trámite
- `formularios-alquileres-y-desahucios-comunicaciones`: Comunicaciones y cartas
- `formularios-alquileres-y-desahucios-contratos-1`: Contratos y pactos I
- `formularios-alquileres-y-desahucios-contratos-2`: Contratos y pactos II

### Demandas, peticiones y solicitudes iniciales (20)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0530 | Demanda para extinguir el arrendamiento de local de negocio (LAU 1964) por necesidad del hijo | `demanda-extinguir-arrendamiento-local-negocio-lau-1964-civ-0530` |
| CIV-0541 | Demanda sucinta de desahucio por falta de pago de las rentas | `demanda-sucinta-desahucio-falta-pago-rentas-civ-0541` |
| CIV-0542 | Demanda sucinta de desahucio por falta de pago con acumulación de la reclamación de rentas | `demanda-sucinta-desahucio-falta-pago-acumulacion-civ-0542` |
| CIV-0569 | Demanda verbal de rentas debidas tras extinguirse el arrendamiento hasta recuperar la posesión | `demanda-verbal-rentas-debidas-tras-extinguirse-civ-0569` |
| CIV-2409 | Demanda para resolver el arrendamiento de vivienda por subrogación inter vivos no comunicada | `demanda-resolver-arrendamiento-vivienda-subrogacion-civ-2409` |
| CIV-2419 | Demanda verbal de desahucio por impago con reclamación de rentas y posibilidad de enervación | `demanda-verbal-desahucio-impago-reclamacion-rentas-civ-2419` |
| CIV-2420 | Demanda verbal de desahucio por impago cuando ya no cabe enervar la acción | `demanda-verbal-desahucio-impago-cuando-ya-no-cabe-civ-2420` |
| CIV-2421 | Demanda verbal de desahucio por vencimiento del plazo del arrendamiento | `demanda-verbal-desahucio-vencimiento-plazo-civ-2421` |
| CIV-2422 | Demanda ordinaria para fijar la renta y reclamar las diferencias adeudadas | `demanda-ordinaria-fijar-renta-reclamar-diferencias-civ-2422` |
| CIV-2423 | Demanda ordinaria para extinguir el derecho del arrendatario sobre una vivienda o local | `demanda-ordinaria-extinguir-derecho-arrendatario-sobre-civ-2423` |
| CIV-2427 | Demanda ordinaria para cobrar rentas adeudadas tras extinguirse el arrendamiento | `demanda-ordinaria-cobrar-rentas-adeudadas-tras-civ-2427` |
| CIV-2430 | Demanda verbal de desahucio por precario contra quien ocupa la vivienda sin pagar renta | `demanda-verbal-desahucio-precario-contra-quien-ocupa-civ-2430` |
| CIV-2431 | Demanda ordinaria de resolución porque la vivienda no es la residencia permanente del inquilino | `demanda-ordinaria-resolucion-porque-vivienda-no-es-civ-2431` |
| CIV-2435 | Demanda ordinaria de resolución por no cumplirse los requisitos de subrogación en la vivienda | `demanda-ordinaria-resolucion-no-cumplirse-requisitos-civ-2435` |
| CIV-2436 | Demanda ordinaria del inquilino que ejercita el retracto por la venta de su vivienda | `demanda-ordinaria-inquilino-ejercita-retracto-venta-civ-2436` |
| CIV-2437 | Demanda ordinaria de resolución por desocupación de la vivienda más de seis meses en un año | `demanda-ordinaria-resolucion-desocupacion-vivienda-mas-civ-2437` |
| CIV-2438 | Demanda ordinaria de resolución por no cumplirse los requisitos de subrogación en el local | `demanda-ordinaria-resolucion-no-cumplirse-requisitos-civ-2438` |
| CIV-2440 | Demanda ordinaria de resolución por obras que alteran la configuración de la vivienda arrendada | `demanda-ordinaria-resolucion-obras-alteran-civ-2440` |
| CIV-2441 | Demanda ordinaria de resolución por subarriendo o cesión no consentidos del local | `demanda-ordinaria-resolucion-subarriendo-cesion-no-civ-2441` |
| CIV-2443 | Demanda ordinaria de resolución por subarriendo o cesión no consentidos de la vivienda | `demanda-ordinaria-resolucion-subarriendo-cesion-no-civ-2443` |
