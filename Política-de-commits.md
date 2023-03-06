Se harán commits atómicos, que permitan un historial de commits claro y legible. Cada commit deberá contener un cambio autocontenido.
(Un commit puede cambiar múltiples archivos, pero debería limitarse a una funcionalidad del sistema).

Los commits seguirán el siguiente formato:
```
<type>: <description> (70 char limit)

[optional body] (line wrap at 80 char)

[optional footer(s)]
```

Valores permitidos para `<type>`:

* `feat` (nueva funcionalidad)
* `fix` (bug fix)
* `docs` (cambios en la documentación)
* `style` (cambios de formato, sin cambios funcionales)
* `refactor` (refactorizar código en producción)
* `test` (añadir nuevos tests, sin cambios funcionales)
* `chore` (cambios de configuración, etc.)  

`<subject>` deberá estar escrito en imperativo y comenzar con mayúscula.

`[optional footer(s)]` podrá incluir:
* Issues cerradas: `Closes #234`, `Closes #123, #245, #992`
* Co-autores del commit: `Co-authored-by: username <name@example.COM>`


