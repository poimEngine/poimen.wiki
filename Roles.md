# Roles y permisos

Un rol reúne el proveedor, las instrucciones, las skills y las preferencias de ejecución que quieres reutilizar. Puedes abrir el catálogo con `R` en navegación o con `poimen role list`.

| Rol | Cuándo usarlo |
| --- | --- |
| `brain` | Dividir y coordinar un encargo. |
| `architect` | Evaluar el diseño de un cambio. |
| `researcher` | Investigar una pregunta antes de implementar. |
| `coder` | Cambiar código en el proyecto. |
| `tester` | Preparar y ejecutar comprobaciones. |
| `reviewer` | Revisar los cambios. |
| `auditor` | Examinar permisos y riesgos. |
| `docs` | Redactar o actualizar documentación. |

## Crear un rol propio

Este ejemplo guarda un rol de usuario llamado `verificador`. Cambia el proveedor si usas otro y elige un nombre libre.

```bash
poimen role create verificador --vendor codex --permission-ceiling ask --skill write-tests
poimen role show verificador
poimen config check
```

Para compartir la definición con otra máquina, ejecuta `poimen role export verificador --out verificador.role.toml`. Revisa el archivo antes de importarlo allí con `poimen role import verificador.role.toml`. Las skills personales también deben estar disponibles en el destino.

## Qué protegen los controles

`permission_ceiling` expresa el límite configurado para el rol. Sus valores son `deny`, `ask`, `edit` y `full`. Comprueba qué permisos aplica realmente el proveedor. Un rol con `worktree` puede usar una copia de trabajo separada del repositorio.

El candado `[RO]` evita que envíes teclas por accidente al proceso. Para intervenir, pulsa `Ctrl-b l` y comprueba el indicador `[RW]`. Este candado solo controla tu entrada en el panel. El programa mantiene sus propios permisos de acceso a archivos.

[Asignar una skill](https://github.com/poimEngine/poimen/wiki/Skills) · [Revisar el árbol de trabajo](https://github.com/poimEngine/poimen/wiki/Git) · [Combinar roles](https://github.com/poimEngine/poimen/wiki/Patrones)
