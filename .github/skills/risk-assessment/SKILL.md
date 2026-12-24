---
name: risk-assessment
description: Identifica y califica riesgos de calidad que se desprenden de la evidencia (probabilidad, impacto, justificación y fuente). Úsala al llenar la hoja Riesgos para evitar listas genéricas.
version: 1.0.0
---
# Evaluación de riesgos de calidad

Un riesgo es válido solo si se puede señalar **qué parte de la evidencia lo sustenta**.

## Dónde buscar riesgos reales
- Reglas con muchas excepciones o condiciones anidadas.
- Cálculos con dinero, fechas, porcentajes o redondeos.
- Integraciones, procesos por lotes y datos que viajan entre sistemas.
- Estados con transiciones poco claras o sin reversa.
- Permisos por rol y datos sensibles.
- Requerimientos ambiguos («rápido», «adecuado», «según corresponda»).
- Dependencias externas, datos de prueba difíciles de obtener y cambios recientes.

## Calificación
- **Probabilidad** (alta, media, baja): según complejidad, novedad y ambigüedad del requerimiento.
- **Impacto** (alto, medio, bajo): según daño al usuario o al negocio si falla (dinero, cumplimiento, seguridad, datos).
- Explica en una frase por qué elegiste esos niveles.

## Reglas
1. Un riesgo por fila, con su requerimiento o fragmento de origen.
2. No agregues riesgos típicos (alcance, plazos, rendimiento, seguridad) si el contenido no los sustenta.
3. Redacta el riesgo como causa → consecuencia: «Si el redondeo del monto difiere entre pantalla y reporte, el cliente verá cifras distintas».
4. Si la evidencia es parcial, dilo en lugar de completar con suposiciones.
5. Prioriza: ordena de mayor a menor exposición (probabilidad × impacto).
