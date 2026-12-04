# Alquileres y desahucios — Demandas y solicitudes III

> Plugin `formularios-alquileres-y-desahucios-demandas-3` · **20 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para los arrendamientos urbanos y rústicos: contratos de vivienda y de local, cesión y subarriendo, actualización de renta, obras, fianza, requerimientos y burofaxes, desahucio por impago, por expiración del plazo y por precario, y reclamación de rentas.

Esta parte reúne: **Demandas y solicitudes III**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-alquileres-y-desahucios-demandas-3:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-alquileres-y-desahucios-demandas-3
/plugin install formularios-alquileres-y-desahucios-demandas-3@formularios-alquileres-y-desahucios-demandas-3
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-alquileres-y-desahucios-demandas-3`.

## Otras partes de esta colección

Los formularios de «Alquileres y desahucios» están repartidos en varios plugins. Instala los que necesites:

- [formularios-alquileres-y-desahucios](https://github.com/DerechoVirtual/formularios-alquileres-y-desahucios): Demandas y solicitudes I
- [formularios-alquileres-y-desahucios-demandas-2](https://github.com/DerechoVirtual/formularios-alquileres-y-desahucios-demandas-2): Demandas y solicitudes II
- [formularios-alquileres-y-desahucios-contestaciones-y-tramite](https://github.com/DerechoVirtual/formularios-alquileres-y-desahucios-contestaciones-y-tramite): Contestaciones y oposiciones y Escritos de trámite
- [formularios-alquileres-y-desahucios-comunicaciones](https://github.com/DerechoVirtual/formularios-alquileres-y-desahucios-comunicaciones): Comunicaciones y cartas
- [formularios-alquileres-y-desahucios-contratos-1](https://github.com/DerechoVirtual/formularios-alquileres-y-desahucios-contratos-1): Contratos y pactos I
- [formularios-alquileres-y-desahucios-contratos-2](https://github.com/DerechoVirtual/formularios-alquileres-y-desahucios-contratos-2): Contratos y pactos II

## Formularios

Este plugin trae 20 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-alquileres-y-desahucios-demandas-3:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
