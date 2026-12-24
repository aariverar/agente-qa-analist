---
name: requirements-extraction
description: Extrae requerimientos atómicos y verificables de documentos funcionales, técnicos o de negocio. Úsala al analizar cualquier fuente para llenar la hoja Requerimientos sin agrupar ni omitir.
version: 1.0.0
---
# Extracción de requerimientos

Objetivo: que cada obligación del documento quede como una fila propia, trazable a su fuente.

## Qué cuenta como requerimiento atómico
Una sola obligación, regla, restricción o comportamiento observable. Si la frase contiene «y», «o», «además» o una lista, probablemente son varios.

Busca de forma activa:
- **Funcionales:** acciones del usuario, procesos, cálculos, validaciones, estados y transiciones, permisos por rol.
- **Datos:** campos, formatos, longitudes, rangos, obligatoriedad, catálogos, valores por defecto.
- **Reglas de negocio:** condiciones «si… entonces…», excepciones, plazos, montos y topes.
- **Interfaces:** mensajes, pantallas, integraciones, archivos de entrada o salida.
- **No funcionales:** solo si el texto los dice (rendimiento, seguridad, disponibilidad, auditoría).

## Reglas
1. Una fila por requerimiento. Nunca resumas con «etc.», «entre otros» o «similares».
2. Conserva el identificador original del documento; si no existe, crea uno provisional y márcalo como tal.
3. Usa la terminología exacta del documento: nombres de pantallas, campos, estados y mensajes.
4. Indica la fuente (documento y ubicación) de cada fila. Si no hay fuente, no es un requerimiento: es una suposición y va a Vacíos.
5. Distingue lo explícito de lo implícito (deducido) en la columna de tipo o estado.
6. No inventes alcance: lo que el documento no dice no se agrega.
7. Si dos fragmentos dicen cosas distintas, registra ambos y pasa la discrepancia a la hoja de contradicciones.

## Autoverificación antes de responder
- Recorriste todos los fragmentos en orden.
- Ninguna fila podría copiarse tal cual a otro proyecto (si es así, es demasiado genérica).
- Cada campo, estado y regla citada aparece al menos en una fila.
