# Tutorial: Cómo implementar una HU en el proyecto (paso a paso)

Este tutorial guía a un equipo inexperto para implementar una Historia de Usuario (HU) en `diccionario-sbvr`, siguiendo nuestras reglas en `docs/ai/`.

> Nota: Siempre escribe y nombra todo en inglés dentro del código, URLs y templates. Los pasos de colaboración pueden estar en español.

## 1) Antes de empezar
1. Asegúrate de tener permisos y el repositorio configurado.
2. Lee rápidamente `README.md` y `docs/ai/` (especialmente `00-ai-contracts.md`).
3. Sincroniza tu entorno local con `main`:
```bash
git checkout main
git pull origin main
```

## 2) Revisa el estado del proyecto
- Abre el proyecto y ejecuta localmente:
```bash
cd dictionaryproject
python manage.py migrate
python manage.py runserver
```
- Navega por la app para entender “hasta dónde va” el proyecto.
- Lee los archivos de la app donde trabajarás (models, views, urls, templates).

## 3) Crea tu rama desde main
Sigue la nomenclatura definida en `docs/ai/03-conventions-naming.md`:
```bash
git checkout -b feature/TASK-<id>-<short-slug>
# Ejemplo: feature/TASK-12-add-term-list
```
- Usa slugs cortos, en inglés, con guiones.

## 4) Implementa cambios mínimos (no rompas el código de otros)
- Prefiere function-based views (FBV).
- Mantén las vistas “delgadas” y la lógica de negocio en servicios/managers.
- Usa `app_name` y nombres de rutas `name='app.action'`.
- Ubica templates en `resources/templates/<app>/<entity>_<action>.html`.
- Agrega índices y `Meta.ordering` si creas modelos/fields muy consultados.
- Usa inglés para nombres de clases, funciones, variables y rutas.

Sugerencia: usa las plantillas de `01-prompt-templates.md` (versión simplificada).

## 5) Prueba bastante (local)
```bash
python manage.py runserver
# Revisa vistas/URLs/templates cambiados
# Si agregaste modelos o campos:
python manage.py makemigrations
python manage.py migrate
```
- Asegúrate de no haber roto otras partes.
- Si es posible, escribe un test básico (ver `02-django-style.md`).

## 6) Commit con buen mensaje
Sigue `00-ai-contracts.md` (estilo de commits):
```bash
git add .
git commit -m "FEAT: <short summary> (TASK-<id>)\n\n- Brief bullet 1\n- Brief bullet 2"
```

## 7) Push de tu rama
```bash
git push -u origin feature/TASK-<id>-<short-slug>
```

## 8) Pull Request (PR)
Abre un PR hacia `main` y usa el checklist simplificado de `00-ai-contracts.md`:
- Branch name correcto
- What changed (claro y corto)
- Migrations (si aplica)
- URLs con `app_name` y `name='app.action'`
- Templates en `resources/templates/`, static en `resources/static/`
- Testing básico
- Documentación actualizada (si cambiaste comportamientos)
- Asigna revisor y anota riesgos

Incluye screenshots si hay cambios de UI.

## 9) Revisión y posible rechazo
- Estate dispuesto a que el PR sea **rechazado** o pida cambios.
- Toma la retroalimentación y ajusta tu rama.
- Evita PRs muy grandes (apunta a ≤ 300 líneas de cambios cuando sea posible).

## 10) Después de merge
- Una vez aprobado y mergeado, vuelve a `main` y sincroniza:
```bash
git checkout main
git pull origin main
```
- Cierra la tarjeta/tarea correspondiente.

## Consejos rápidos
- No uses `print()` para depurar en vistas; usa logging.
- Mantén las vistas simples (FBV) y evita lógica compleja en templates.
- Todo en inglés en el código y rutas.
- Pide ayuda si bloqueas al equipo o ves conflictos.
