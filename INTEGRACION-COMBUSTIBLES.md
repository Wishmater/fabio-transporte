# Integración de la sección de combustibles

La sección de venta de gasolina y diésel se ubicó inmediatamente debajo de la portada principal, en la parte superior de la página y antes de Misión, Visión y el resto del contenido corporativo.

Incluye:

- Ubicación: Habana Nueva, Guanabacoa, La Habana.
- Compra mínima: 100 litros.
- Somos MIPYME.
- Damos Factura.
- Teléfono: 55150045, con enlace para llamar desde móviles.

Archivos relevantes:

- `src/routes/+page.svelte`
- `static/others/anuncio-gasolina-diesel.webp`

La imagen publicitaria está optimizada en formato WebP.

## Seguridad y despliegue

En esta copia, la credencial de despliegue que estaba escrita directamente en los workflows fue sustituida por la variable protegida `NETLIFY_AUTH_TOKEN`. Si se usa ese workflow, configura un secreto de repositorio de GitHub con ese nombre y revoca/regenera la credencial anterior.
