---
name: criterio-a-prueba
description: Convierte un criterio EARS o un escenario dado-cuando-entonces de reembolsos parciales en una prueba pendiente de pytest. Usar cuando se pide escribir la prueba de un criterio de la spec de reembolsos.
---

# Criterio a prueba

1. Leer el criterio y su escenario en `specs/001-reembolsos-parciales/spec.md` o en `docs/spec/criterios_reembolso.md`.
2. Agregar la prueba al final de `tests/test_spec_reembolsos.py`, sin cambiar las que ya existen. Nombre: `test_<comportamiento>`, con la marca `@PENDIENTE`.
3. Copiar el criterio EARS como comentario al comienzo de la prueba.
4. Importar `evaluar_reembolso_parcial` de `app.reembolsos` dentro de la función, no arriba del archivo.
5. Montos con `Decimal("...")` escrito como texto, nunca `float`.
6. Llamar con `monto_original`, `ya_reembolsado` y `monto_pedido`. Si el escenario es un rechazo, verificar `resultado["aprobado"]` y `resultado["codigo"]`. Si es una aprobación, verificar solo `resultado["aprobado"]`: la spec no define otras claves, así que no inventes ninguna.
7. Correr `uv run --frozen pytest -q tests/test_spec_reembolsos.py`: la prueba nueva debe salir como `xfailed`, no como error. Si no puedes ejecutarlo, escribe el comando igual para que la persona lo corra.
