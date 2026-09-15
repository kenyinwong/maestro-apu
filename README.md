# Maestro APU

Aplicación web para crear **análisis de precios unitarios (APU)** y **presupuestos itemizados** de construcción en Chile.

**Úsala en línea:** https://kenyinwong.github.io/maestro-apu/

## Qué hace

- Presupuesto itemizado por secciones, con gastos generales, utilidad, IVA y equivalencia en UF (valor diario desde mindicador.cl).
- Análisis de cada partida: materiales con pérdida, mano de obra con leyes sociales, equipos y subcontratos.
- 629 plantillas de partidas con su análisis, ordenadas según el Itemizado Técnico de Construcción del MINVU (Res. Ex. 7713/2017).
- Base de 735 precios referenciales de mercado, con enlaces de búsqueda a Sodimac, Easy, Imperial, Construmart y Limatco.
- Importa itemizados desde Excel o CSV (reconoce las columnas aunque vengan en otro orden), listados de APU y modelos de [archiblocks.cl](https://archiblocks.cl), que cubica automáticamente.
- Exporta a Excel, JSON e impresión/PDF.

Todo funciona en el navegador: no hay servidor ni cuenta, y el proyecto se guarda en el propio equipo (`localStorage`). Para moverlo entre equipos usa **Guardar** / **Abrir** (JSON).

## Precios

Los valores son **referenciales** (agosto 2026, IVA incluido, Región Metropolitana) y no constituyen cotización. La cotización automática en las cinco tiendas requiere un pequeño proxy en servidor (PHP o Python), que no puede correr en GitHub Pages; en esta versión en línea se usan los enlaces de búsqueda de cada tienda.

---

© crearcodex.com · Derechos reservados
