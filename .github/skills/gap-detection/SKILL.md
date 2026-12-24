---
name: gap-detection
description: Detecta vacíos, ambigüedades y contradicciones en los requerimientos y formula la pregunta pendiente para cada una. Úsala al llenar la hoja Vacíos y Contradicciones.
version: 1.0.0
---
# Detección de vacíos y contradicciones

Esta hoja protege al equipo de construir y probar sobre supuestos. Búscala activamente; no esperes a que el documento la muestre.

## Lista de comprobación
- **Campos:** sin formato, longitud, obligatoriedad o mensaje de error.
- **Estados:** sin transición definida, sin estado final o sin camino de regreso.
- **Roles:** acciones sin permiso asignado o permisos contradictorios.
- **Errores:** casos de falla sin mensaje ni tratamiento (timeout, dato duplicado, servicio caído).
- **Datos:** valores límite no definidos, catálogos incompletos, datos de ejemplo ausentes.
- **Términos ambiguos:** «rápido», «adecuado», «según corresponda», «cuando sea necesario».
- **Contradicciones:** el mismo dato con valores distintos entre fragmentos o documentos; reglas que no pueden cumplirse a la vez.
- **Dependencias:** sistemas, ambientes o decisiones externas que el documento da por hechas.

## Cómo registrarlas
- Tipo: vacío, ambigüedad o contradicción.
- Descripción concreta con las palabras del documento.
- Fuente: dónde aparece (o dónde debería aparecer).
- **Pregunta pendiente:** una pregunta cerrada que quien decide pueda responder, por ejemplo «¿El monto máximo por póliza es 50 000 o 100 000?».

## Reglas
1. Una fila por hallazgo; no mezcles.
2. No resuelvas tú la duda: formula la pregunta.
3. La hoja puede quedar vacía solo si, tras revisar la lista, de verdad no hay nada que reportar.
4. Si el documento fue analizado por bloques, contrasta también entre bloques.
