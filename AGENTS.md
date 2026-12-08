# AGENTS.md · LegacyPay

## Comandos
- Instalar: `uv sync --all-groups`
- Pruebas: `uv run --frozen pytest -q`
- Estilo: `uv run --frozen ruff check .`
- Tipos: `uv run --frozen mypy app/ --ignore-missing-imports`
- Una tarea está terminada cuando pruebas, estilo y tipos pasan.

## Reglas
- Montos de dinero con `Decimal`, nunca `float`.
- No leer, mostrar ni modificar `.env`.
- No agregar dependencias sin explicar por qué.
- Pagos y reembolsos: cambios chicos, con prueba; los revisa una persona.

## Dónde está cada cosa
- API: `app/main.py`
- Spec de reembolsos: `specs/001-reembolsos-parciales/spec.md`
- Criterios: `docs/spec/`
- Criterios como pruebas: `tests/test_spec_reembolsos.py`
- Decisiones de arquitectura: `docs/adr/` (planificado, aún no existe)
