# Gestión de issues de GitHub

## Redacción de issues

Cuando el usuario pida una issue, redactar en español usando su explicación en lenguaje natural y el contexto pertinente del chat. Reconocer expresiones equivalentes sin exigir una frase exacta ni distinguir mayúsculas y minúsculas.

### Selección de plantilla

- issue bug, “issue de bug” o equivalente: .github/ISSUE_TEMPLATE/bug.md.
- issue feature, “issue de funcionalidad” o equivalente: .github/ISSUE_TEMPLATE/feature.md.
- issue release, “issue de liberación” o equivalente: .github/ISSUE_TEMPLATE/release.md.

Leer la plantilla correspondiente cada vez. Las plantillas existentes son la fuente del formato; no duplicarlas en estas instrucciones ni modificarlas para completar un borrador. Si falta la plantilla solicitada, informar de ello.

### Contexto y precisión

- Usar únicamente información proporcionada por el usuario y hechos comprobados del trabajo pertinente.
- Distinguir lo solicitado, lo implementado y lo verificado. No presentar pruebas propuestas como ejecutadas.
- No inventar pasos de reproducción, causas, versiones, commits, entornos, responsables, enlaces, resultados de QA ni aprobaciones. Indicar Por confirmar cuando falte información y usar No aplica solo cuando esté justificado.
- Formular criterios de aceptación claros y comprobables.
- Excluir credenciales, secretos y datos personales.

### Entrega

- Entregar un título propuesto y el cuerpo completo en Markdown listo para GitHub.
- Respetar encabezados, orden, tablas y casillas de la plantilla.
- Omitir el bloque YAML inicial y los comentarios HTML del borrador final.
- Mantener las casillas sin marcar salvo que exista evidencia explícita.
- issue bug, issue feature e issue release solicitan únicamente un borrador y no autorizan publicación ni implementación.

## Publicación de issues

- publica issue bug, publica issue feature y publica issue release, o peticiones explícitas equivalentes, autorizan redactar y crear la issue con la plantilla correspondiente.
- Destino: repositorio CLN-Informatica/smart-sales-privacy, proyecto [CLN Planning](https://github.com/orgs/CLN-Informatica/projects/2), campo Status con opción Backlog.
- Antes de publicar, verificar el repositorio, el proyecto exacto, la opción de estado y que no exista una issue inequívocamente duplicada.
- No confundir una vista llamada Backlog con la opción Backlog del campo Status.
- Tras crearla, añadirla al proyecto, establecer Status = Backlog, verificar el resultado y devolver el enlace.
- Si falla un paso posterior a la creación, conservar el enlace y reintentar solo el paso pendiente; no crear otra issue.
- Si faltan conexión o permisos, informar del impedimento concreto y conservar el borrador. Nunca afirmar que se publicó o se colocó en Backlog sin evidencia.