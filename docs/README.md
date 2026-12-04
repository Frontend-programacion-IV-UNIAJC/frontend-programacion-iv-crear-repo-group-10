# Documentación de SaborU

Todo lo que se decidió antes de escribir código, en el orden en que se hizo.

| # | Documento | Qué decide |
|---|---|---|
| 1 | [Briefing](01-briefing/briefing.md) | Qué problema se resuelve y para quién |
| 2 | [Acta de cierre](02-acta-cierre/acta-de-cierre.md) | Qué entra y qué no entra en la versión 1 |
| 3 | [Wireframe](03-wireframe/Wireeframeindex.html) | Qué va dónde, en gris ([captura](03-wireframe/referencia-completa.png)) |
| 4 | [Mockup](04-mockup/README.md) | Cómo se ve cada pantalla |
| 5 | [Prototipo](05-prototipo/prototipo.md) | Cómo se navega entre pantallas |
| 6 | [Guía de interfaz](06-guia-interfaz/guia-de-interfaz-saboru.md) | Por qué cada decisión visual es la que es |

```
BRIEFING -> ACTA -> WIREFRAME -> MOCKUP -> PROTOTIPO -> CÓDIGO
```

---

## Lo que quedó construido

| Parte | Qué tiene |
|---|---|
| Diseño y navegación | Variables de color, tipo y espacio, `Layout`, `Header`, `Footer`, `Boton`, `Etiqueta`, portada y las seis rutas |
| Componentes del catálogo | `Card`, `CardGrid`, `BarraDeBusqueda`, `Filtros`, `Paginacion`, `Estado`, `Esqueleto` |
| Datos reales | `src/services/api.js` pide a TheMealDB al construir. El detalle sale de `getStaticPaths` |
| Interactividad | Búsqueda, filtros, paginación, favoritos con `localStorage` y formulario validado |
| Cierre | Accesibilidad, rendimiento con Lighthouse, página 404, README y [evidencias](evidencias/README.md) |
