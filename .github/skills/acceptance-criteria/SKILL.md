---
name: acceptance-criteria
description: Redacta criterios de aceptación verificables y medibles, distinguiendo los documentados de los propuestos. Úsala al llenar la hoja Criterios Propuestos.
version: 1.0.0
---
# Criterios de aceptación

Un criterio es bueno si dos personas distintas llegan al mismo veredicto al revisarlo.

## Formato recomendado
Dado un contexto, cuando ocurre una acción, entonces se observa un resultado concreto.
- Contexto: estado inicial y datos relevantes.
- Acción: lo que hace el usuario o el sistema.
- Resultado: lo observable (mensaje, valor, estado, registro), con cifras o textos exactos cuando existan.

## Reglas
1. Al menos un criterio por requerimiento que no tenga uno documentado.
2. Marca el **origen**: «documentado» si el texto fuente lo dice; «propuesto» si lo deduces. Los propuestos quedan **pendientes de aprobación**.
3. Medible: evita «correcto», «adecuado», «rápido». Usa límites, mensajes o estados.
4. Un solo resultado verificable por criterio.
5. Relaciona cada criterio con el identificador del requerimiento.
6. Incluye el camino negativo cuando el requerimiento tiene una validación o restricción.
7. No incluyas pasos de implementación ni de prueba: eso corresponde a Test Designer.

## Ejemplos de reescritura
- Mal: «El sistema valida el monto».
- Bien: «Dado un monto mayor al tope de la póliza, cuando el usuario confirma, entonces el sistema rechaza la operación y muestra el mensaje definido en el requerimiento».
