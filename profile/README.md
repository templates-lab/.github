# templates-lab

Organización dedicada a crear y mantener **plantillas de desarrollo** reutilizables: puntos de partida listos para producción que resuelven desde el día uno las decisiones que normalmente se repiten en cada proyecto nuevo.

## Qué vas a encontrar acá

Cada repo de esta organización es una plantilla independiente, enfocada en un stack o tipo de proyecto, que cubre típicamente:

- **Arquitectura** — estructura de carpetas, capas, patrones (hexagonal, monolito modular, microservicios, etc.) según el tipo de proyecto.
- **Tooling** — linting, formateo, gestión de dependencias, pre-commit hooks.
- **CI/CD** — pipelines base (build, test, lint, deploy) listos para adaptar.
- **Testing** — configuración y ejemplos de tests unitarios/integración desde el arranque.
- **Infraestructura** — Dockerfiles, IaC o manifiestos base cuando aplica (k8s, Terraform, etc.).
- **Documentación** — convenciones de commits, guía de contribución, decisiones de arquitectura (ADRs).

## Cómo usar una plantilla

1. Elegí el repo que más se ajuste al proyecto que vas a arrancar.
2. Usá "Use this template" en GitHub (o `degit`/clonado + reinit de git) para generar un repo nuevo a partir de ella.
3. Ajustá lo específico del proyecto (nombre, dominio, variables de entorno) y arrancá.

## Convenciones

- Cada plantilla es autocontenida: se puede clonar y correr sin depender de otras plantillas de esta organización.
- Los cambios de arquitectura o decisiones no triviales se documentan en el propio repo (README o carpeta `docs/adr`).
