# Pair programming · colaboración técnica

El pair programming es una práctica de programación colaborativa: **dos personas trabajan juntas sobre el mismo problema**. El *driver* escribe el código y el *navigator* revisa alternativas, riesgos y decisiones; los roles **se intercambian** a mitad de la sesión.

No sustituye a las ceremonias de Scrum ni es un requisito de Scrum: es la forma acordada en el reto para compartir conocimiento y revisar los puntos complejos del contrato R2AE.

## Requisito del Reto 2

- **Dos sesiones por sprint** y **cuatro en total**.
- Duración de **40–50 minutos** por sesión.
- **Rotación de roles** dentro de la sesión (no vale que uno haga siempre de driver).
- En cada sprint **cada integrante debe pasar por los dos roles**.
- Cada sesión deja **evidencia** enlazada: la coautoría de commits complementa el registro, pero no demuestra por sí sola que se trabajó en pareja.

## Evidencias mínimas de cada sesión

| Campo | Descripción |
|---|---|
| Fecha y duración | Día de la sesión y minutos reales |
| Issue | Issue del tablero sobre la que se trabajó |
| Participantes y roles | Quién empieza como driver y quién como navigator |
| Intercambio de funciones | Minuto del cambio y quién pasa a cada rol |
| Decisión técnica | La decisión concreta que se tomó y por qué |
| Resultado | Qué quedó hecho (prueba, corrección, refactor) |
| Enlace a código o PR | Commits, PR o archivo donde se ve el resultado |

## Registros del Reto 2

> Los cuatro registros son obligatorios en el Anexo II. Completa las fechas, los participantes y los enlaces reales: son datos que solo el equipo tiene y el profesorado contrasta con el historial de Issues, commits y PR.

### PP-01 · Sprint 1

- **Fecha:** `30/10`
- **Duración:** 45 min
- **Issue:** `selector archivos javafx/android/python`
- **Participantes:** `Carlos y Kenneth`
- **Rotación de roles:**
  - Minutos 0–22: `Carlos` (driver) · `Kenneth` (navigator)
  - Minutos 22–45: `Kenneth` (driver) · `Carlos` (navigator)
- **Decisión técnica:** `Varios selectores de archivos en javafx y el de destino sea la carpeta de destino`
- **Resultado:** `Satisfactorio`
- **Evidencias:** `selector archivos javafx/android/python`

### PP-02 · Sprint 1

- **Fecha:** `5/11`
- **Duración:** 45 min
- **Issue:** `Descifrado cesar Android`
- **Participantes:** `Kenneth y Koldo`
- **Rotación de roles:**
  - Minutos 0–22: `Kenneth` (driver) · `Koldo` (navigator)
  - Minutos 22–45: `Koldo` (driver) · `Kenneth` (navigator)
- **Decisión técnica:** `Utilizar los caracteres ASCII imprimibles`
- **Resultado:** `Satisfactorio`
- **Evidencias:** `Descifrado cesar Android`

### PP-03 · Sprint 2

- **Fecha:** `9/11`
- **Duración:** 45 min 
- **Issue:** `Estados de juego Unity`
- **Participantes:** `Kenneth y Koldo`
- **Rotación de roles:**
  - Minutos 0–22: `Koldo` (driver) · `Kenneth` (navigator)
  - Minutos 22–45: `Kenneth` (driver) · `Koldo` (navigator)
- **Decisión técnica:** `El fantasma no avanzara continuamente, tendra puntos especificos a los que ira y se dentendra`
- **Resultado:** `Satisfactorio`
- **Evidencias:** `Estados de juego Unity`

### PP-04 · Sprint 2

- **Fecha:** `11/11`
- **Duración:** 45 min 
- **Issue:** `Pruebas cifrado / descrifrado`
- **Participantes:** `Carlos y Koldo`
- **Rotación de roles:**
  - Minutos 0–22: `Carlos ` (driver) · `Koldo` (navigator)
  - Minutos 22–45: `Koldo` (driver) · `Carlos ` (navigator)
- **Decisión técnica:** `Se ha implementado bien todos los descifrados`
- **Resultado:** `Satisfactorio`
- **Evidencias:** `Pruebas cifrado / descrifrado`

## Parejas previstas en el contrato

El contrato propone estas parejas y temas; sirven de guía si algún registro queda sin asignar:

| Fase | Pareja | Tema |
|---|---|---|
| Discovery | Carlos + Koldo | Revisión del formato R2AE |
| Discovery | Koldo + Kenneth | Ensayo de interoperabilidad entre clientes |
| Sprint 1 | Carlos + Kenneth | Rutas de entrada/salida JavaFX y Android |
| Sprint 1 | Kenneth + Koldo | Normalización del cifrado César |
| Sprint 2 | Carlos + Kenneth | Unity (estados, físicas) |
| Sprint 2 | Carlos + Koldo | Pruebas R2AE y cobertura |

## Plantilla para una sesión nueva

```markdown
### PP-0X · Sprint N
- Fecha: AAAA-MM-DD · Duración: 45 min
- Issue: #NN — <título>
- Participantes: A (driver 0–22, navigator 22–45) · B (navigator 0–22, driver 22–45)
- Decisión técnica: <qué se decidió y por qué>
- Resultado: <qué quedó hecho>
- Evidencias: <enlaces a PR, commit o archivo>
```

## Buenas prácticas acordadas

- Compartir pantalla y turnarse el teclado de verdad; el navigator no se limita a mirar.
- Anotar la decisión técnica **al terminar**, no al final del sprint.
- Si la sesión se alarga más de 50 minutos, se registra igualmente el tiempo real y se justifica.
- Enlazar siempre la Issue: el professorado contrasta el registro con el historial de GitHub.
