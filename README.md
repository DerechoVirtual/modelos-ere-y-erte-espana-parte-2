# ERE, ERTE y Mecanismo RED (parte 2 de 2) · España

> Plugin `modelos-ere-y-erte-espana-parte-2` · **19 formularios** · parte 2 de 2 · requiere Jurisprudenciator

## Para qué sirve

Despido colectivo y ERTE: 19 formularios revisados el 17-11-2026, cada uno convertido en una skill que lo rellena paso a paso (periodo de consultas, comisión negociadora, ERTE por causas ETOP y fuerza mayor, Mecanismo RED, autoridad laboral). Parte 2 de 2: demandas, papeletas y reclamaciones previas, escritos y solicitudes, actas, acuerdos, planes y protocolos, documentos, certificados y modelos oficiales. Requiere Jurisprudenciator conectado: sin él las skills no redactan ni verifican nada.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el escrito en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

Esta parte trae:

- **Demandas, papeletas y reclamaciones previas** (7)
- **Escritos y solicitudes** (1)
- **Actas, acuerdos, planes y protocolos** (8)
- **Documentos, certificados y modelos oficiales** (3)

## Las 2 partes de este plugin

«ERE, ERTE y Mecanismo RED · España» se ha dividido en 2 plugins para que cada uno cumpla el tamaño máximo del directorio de Claude. Instala la parte que necesites o todas:

- Parte 1: [`modelos-ere-y-erte-espana`](https://github.com/DerechoVirtual/modelos-juridicos-laboral-espana/tree/main/plugins/modelos-ere-y-erte-espana) · Cartas y comunicaciones a la plantilla
- **Parte 2: [`modelos-ere-y-erte-espana-parte-2`](https://github.com/DerechoVirtual/modelos-ere-y-erte-espana-parte-2)** · Demandas, papeletas y reclamaciones previas, Escritos y solicitudes, Actas, acuerdos, planes y protocolos, Documentos, certificados y modelos oficiales

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del escrito (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el escrito con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/modelos-ere-y-erte-espana-parte-2:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de presentarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/modelos-ere-y-erte-espana-parte-2
/plugin install modelos-ere-y-erte-espana-parte-2@modelos-ere-y-erte-espana-parte-2
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/modelos-ere-y-erte-espana-parte-2`.

## Formularios

La lista completa de esta parte, con el número y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/modelos-ere-y-erte-espana-parte-2:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
