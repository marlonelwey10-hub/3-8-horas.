# Cada 3,8 horas · Siniestros de tránsito en Ecuador

Página web interactiva de 3 capítulos hecha con HTML, CSS, JavaScript y p5.js.

## Capítulos
1. **Impacto:** el auto de las víctimas (se arrastra por 2020–2025) y el mapa de manchas por provincia (Costa, Sierra, Oriente).
2. **La rueda:** una llanta que se gira para analizar los trimestres de 2025–2026 (muertos y heridos).
3. **¿Y si cambiamos?:** simulador con radares y escenarios basados en datos de distracción y velocidad.

## Fuente de datos
Agencia Nacional de Tránsito (ANT), procesada por el Instituto Nacional de Estadística y Censos (INEC):
Siniestros de Tránsito, IV trimestre 2025 y II trimestre 2026 (datos provisionales).
Las cifras del capítulo 3 son un cálculo educativo, no una predicción oficial.

## Heurísticas de Nielsen aplicadas
| Heurística | Ejemplo en la interfaz |
|---|---|
| Visibilidad del estado | Barra de progreso superior y menú que marca el capítulo actual |
| Relación con el mundo real | Llanta, auto, radares, semáforo |
| Control y libertad | Botones Reiniciar, Quitar filtro y navegación libre |
| Consistencia | Mismos botones; rojo = muertos, ámbar = heridos |
| Prevención de errores | Barras con límites, máximo 5 radares |
| Reconocimiento | Botones con texto y emoji; tooltips con el dato |
| Flexibilidad | Escenarios rápidos o barras manuales; tecla ? para ayuda |
| Diseño minimalista | Una idea por bloque y mucho espacio en blanco |
| Recuperación de errores | Avisos claros, por ejemplo “Máximo 5 radares” |
| Ayuda y documentación | Botón “? Cómo se usa” y “Qué hacer” en cada bloque |

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub.
2. Sube estos archivos (Add file → Upload files).
3. Ve a Settings → Pages → Branch: `main` / carpeta `/ (root)` → Save.
4. En unos minutos la página queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
