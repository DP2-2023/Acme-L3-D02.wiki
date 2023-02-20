Atomic commits will be produced, allowing a clear, readable commit history. Each commit must contain one self-contained change.
(A commit may change multiple files, but it should be limited to a single system function).


Commits must follow the following template:

```
<type>[optional scope]: <description> (70 char limit)

[optional body] (line wrap at 80 char)

[optional footer(s)]
```

Allowed values for `<type>`:

* `feat` (new feature)
* `fix` (bug fix)
* `docs` (changes to documentation)
* `style` (formatting, missing semi colons, etc; no code change)
* `refactor` (refactoring production code)
* `test` (adding missing tests, refactoring tests; no production code change)
* `chore` (updating grunt tasks etc; no production code change)

`<subject>` must be capitalized and written using the imperative, present tense.

`[optional footer(s)]` may include:
* Closed issues: `Closes #234`, `Closes #123, #245, #992`
* Commit co-authors: `Co-authored-by: username <name@example.COM>`

***
Se harán commits atómicos, que permitan un historial de commits claro y legible. Cada commit deberá contener un cambio autocontenido.
(Un commit puede cambiar múltiples archivos, pero debería limitarse a una funcionalidad del sistema).

Los commits seguirán el siguiente formato:
```
<type>[optional scope]: <description> (70 char limit)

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


