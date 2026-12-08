# Casos de prueba de la skill `vender-mi-app-b2b`

Cada caso es un pedido de un usuario y lo que una buena respuesta tiene que hacer. Se corren con el plugin
cargado y sin él, y se comparan las dos respuestas:

```bash
# Con la skill
claude -p "<pedido>" --plugin-dir plugins/gtm-os --add-dir plugins/gtm-os
# Sin la skill
claude -p "<pedido>"
```

`--add-dir` hace falta porque, con el plugin cargado desde una carpeta local, Claude necesita permiso para
leer las referencias. Corré cada caso en una carpeta vacía (el caso 8 necesita la preparación que
describe).

Un caso pasa si la respuesta con la skill cumple todos sus criterios. Los casos están en
[casos.md](casos.md). Correlos antes de publicar una versión nueva de la skill.
