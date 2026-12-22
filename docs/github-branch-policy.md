# Política de ramas e issues

Las ramas `develop` y `master` aceptan cambios únicamente mediante pull requests. GitHub valida que cada commit del PR mencione al menos una issue existente del mismo repositorio.

Referencias aceptadas en el mensaje del commit:

- `#123`
- `CLN-Informatica/repositorio#123`
- `https://github.com/CLN-Informatica/repositorio/issues/123`

Una referencia a otro pull request no cuenta como issue.

## Protección local preventiva

Los hooks versionados bloquean pushes directos a `develop` y `master`, y comprueban el formato de la referencia antes de crear el commit. Actívalos una vez por clon:

```powershell
./scripts/install-git-hooks.ps1
```

o:

```sh
./scripts/install-git-hooks.sh
```

Los hooks locales pueden omitirse deliberadamente; la regla remota de GitHub y el check obligatorio son la autoridad final.