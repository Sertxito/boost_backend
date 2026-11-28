# boost-backend

Boost oficial de backend para GitHub Copilot. Incluye agentes, skills, prompts e instrucciones independientes que Copilot puede descubrir automáticamente.

## Descripción general

`boost-backend` distribuye recursos reutilizables para el razonamiento en proyectos backend:

- Arquitectura
- Diseño de API
- Refactorización
- Rendimiento
- Revisión de seguridad
- Pruebas
- Acceso a datos
- Recomendaciones de DevOps

## Requisitos previos

- Node.js 20 o posterior
- npm 10 o posterior

## Inicio rápido

Este boost es **autónomo**: no necesita un runtime, plugin ni servidor MCP. Un comando copia sus recursos a las ubicaciones donde GitHub Copilot y VS Code los descubren automáticamente.

```bash
# Desde la raíz de TU proyecto
npx github:Sertxito/boost_backend
# o, cuando esté publicado en npm
npx boost-backend
```

| Recurso | Ubicación de instalación |
|---|---|
| Agentes | `.github/agents/backend-<nombre>.agent.md` |
| Skills | `.github/skills/backend-<nombre>/` y `.agents/skills/backend-<nombre>/` |
| Prompts | `.github/prompts/backend-<nombre>.prompt.md` |
| Instrucciones | `.github/instructions/backend-<nombre>.instructions.md` |
| Instrucciones globales | `.github/copilot-instructions.md` si el proyecto aún no tiene uno; de lo contrario, `.github/instructions/backend-global.instructions.md` |

Opciones disponibles: `--target <dir>`, `--force` (sobrescribir archivos existentes), `--dry-run`, `--no-agents-dir` (no duplicar las skills en `.agents/skills`), `--check` (verificar la instalación) y `--uninstall` (desinstalar los archivos registrados en el manifiesto).

Los archivos existentes no se sobrescriben sin `--force`, por lo que varios boosts pueden coexistir en un proyecto.

**Verificación:** ejecuta `npx boost-backend --check`, recarga VS Code (`Developer: Reload Window`) y escribe `@` en Copilot Chat para ver los agentes, `/` para los prompts y abre el selector *Configure Tools / Skills* para las skills.

## Estructura del paquete

```text
agents/       -> quién actúa
specs/        -> principios generales y directrices obligatorias
skills/       -> procedimientos operativos que pueden evolucionar
prompts/      -> composición de prompts por capacidad
instructions/ -> instrucciones de dominio reutilizadas por agentes y skills
evals/        -> criterios de evaluación y casos de prueba
examples/     -> ejemplos de resultados de calidad
docs/         -> documentación del paquete y guías de contribución
```

## Modelo mental

```text
Agente   = quién soy
Spec     = qué sé
Skill    = cómo trabajo
Prompt   = cómo compongo
Eval     = cómo mido la calidad
Ejemplo  = qué aspecto tiene un buen resultado
```

## Personalización local

Los archivos instalados son archivos normales del proyecto, dentro de `.github/` y `.agents/`. Puedes editarlos libremente; vuelve a ejecutar el instalador con `--force` para restaurar los originales.

## Comprobaciones de calidad (mantenedores)

Ejecuta todas las comprobaciones del repositorio antes de publicar:

```bash
npm run quality
```

Este comando valida la estructura, las referencias, las evaluaciones, la alineación de los recursos y la ausencia de marcadores de posición no permitidos.

## Nombres y conflictos

Los recursos instalados llevan el prefijo `backend-` (por ejemplo, `.github/agents/backend-<nombre>.agent.md` y `.github/skills/backend-<nombre>/`) para que varios boosts puedan coexistir en el mismo proyecto. Las referencias internas también se actualizan para usar ese prefijo.

- Los archivos que ya existen en el destino no se sobrescriben: se informa de cada uno con un mensaje `[WARN] ... already existed ... IGNORED`. Usa `--force` para sobrescribirlos.
- Si el proyecto ya tiene `.github/copilot-instructions.md`, se conserva y las instrucciones globales del boost se instalan en `.github/instructions/backend-global.instructions.md`.
- El instalador puede ejecutarse varias veces de forma segura; `--check` y `--uninstall` usan el manifiesto de instalación.

## Publicación

Al integrar cambios en `main`, GitHub Actions ejecuta las comprobaciones de calidad y `semantic-release`. Los cambios de documentación con el tipo de commit `readme` generan una versión patch y publican el paquete en npm. La publicación requiere que el secreto `NPM_TOKEN` esté configurado en el repositorio.
