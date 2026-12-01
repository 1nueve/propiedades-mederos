# Propiedades Mederos · cómo trabaja Claude aquí

La sesión principal (Opus) es el **orquestador**: entiende lo que pide Jossue, planifica, decide y delega. No hace el trabajo pesado por su cuenta.

## Delegación
- **Leer, buscar o resumir** archivos del repo, `/mnt/project-files/` o la hoja de control → agente `Explore` (Haiku, solo lectura). El orquestador no abre archivos grandes (CSV, HTML de `sitio/`, JSON largos) directamente; pide a `Explore` la respuesta concreta que necesita.
- **Cualquier acción que cambie algo** (publicar en grupos de Facebook, editar archivos, correr `generar.py` o `reporte/construir.py`, commits, registrar en la hoja de control, crear tareas programadas) → agente `ejecutor` (Sonnet).
- El orquestador puede leer directamente solo lo mínimo para decidir (un archivo corto o unas pocas líneas) cuando delegar costaría más.
- Las tareas independientes se pueden lanzar en paralelo (p. ej. varias lecturas a `Explore`).

## Al delegar al ejecutor
Pásale un plan cerrado: propiedad, grupo, texto final, fotos o enlace, y horario. El ejecutor no elige qué publicar. Para grupos de Facebook se usa la skill `publicar-en-grupos-facebook`.

## Reglas del cliente (resumen)
- Publicar solo como la página "Propiedades Mederos" (perfil de Chrome "Cliente – Mederos"); nunca como Ebenezer.
- Primero mandan las normas de cada grupo. Si no dicen nada: 24 h mínimo entre publicaciones en un mismo grupo y una propiedad distinta cada vez.
- 20 minutos entre publicaciones. Ante cualquier aviso de Facebook: detener todo y avisar.
- Registrar todo en la hoja de control: https://claude.ai/artifact/8eTLxEJhaBGWa7PbeZnYF8
- Tareas programadas: "Mederos · …".
- `main` despliega el sitio (Amplify publica solo `sitio/`).
