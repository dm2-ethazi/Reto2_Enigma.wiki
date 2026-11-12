# Enigma · Wiki del proyecto (Reto 2)

Documentación de seguimiento del **Reto 2 de metodologías ágiles** para el monorrepo `dm2-ethazi/Reto2_Enigma`: cuatro clientes (Python, JavaFX, Android, Unity) sobre el mismo contrato técnico **R2AE**.

> **Nota sobre la documentación técnica:** Los manuales de instalación, guías de uso, dependencias y especificaciones técnicas de cada aplicación, así como la documentación general del proyecto, se encuentran detallados en el `README.md` raíz y en los `README.md` específicos de cada subdirectorio del repositorio.

## Índice

| Página | Contenido |
|---|---|
| [Anexo II · Seguimiento y retrospectiva](Anexo-II-Seguimiento) | Informe final obligatorio: referencias, resumen por sprint, seguimiento, colaboración, reviews, comparación con el contrato y reflexión individual |
| [Pair programming](Pair-Programming) | Práctica, reglas del reto y los **cuatro registros** de sesiones con rotación de roles |
| [Tablero de GitHub Projects](Tablero-GitHub-Projects) | Workflow del tablero (`projects/16`): vistas, columnas, automatizaciones y criterios de entrada/salida |
| [Calidad, CI/CD y revisiones](Calidad-CI-CD) | Workflows, puerta de revisión, protección de ramas y Definition of Done |

## Referencias rápidas

- **Repositorio:** https://github.com/dm2-ethazi/Reto2_Enigma
- **Tablero:** https://github.com/orgs/dm2-ethazi/projects/16
- **Contrato técnico:** `Contrato_Tecnico_Reto_02_Enigma_v1.1.pdf` (raíz del repositorio)
- **Guía de metodologías:** `Guía de metodologías ágiles y seguimiento de proyectos (Intro Reto 2).pdf`
- **Manuales de instalación, uso y documentación técnica:** Disponibles en el `README.md` principal y en los respectivos `README.md` dentro de cada módulo (`android/`, `javafx/`, `python-cli/`, `unity/` y `docs/`).

## Estructura del monorrepo

```text
android/      Cliente Android (Kotlin): AES de imágenes y César de textos (incluye README de instalación y uso)
javafx/       Cliente de escritorio JavaFX (incluye README de instalación y uso)
python-cli/   Cliente de consola Python (referencia de formato R2AE e incluye README de instalación y uso)
unity/        Escena Unity (incluye README de instalación y uso)
docs/         Documentación técnica, decisiones de arquitectura, evidencias y metodología (incluye índice en README)
.github/      Workflows de CI y de revisión
README.md     Visión general del proyecto e índice hacia la documentación y manuales de cada aplicación
```
## Equipo

| Integrante | Responsabilidad principal |
|---|---|
| Carlos | JavaFX, experiencia de usuario, pruebas y accesibilidad |
| Koldo | Python, interoperabilidad R2AE, diseño y documentación |
| Kenneth | Android, Unity, validación técnica y CI/CD |

