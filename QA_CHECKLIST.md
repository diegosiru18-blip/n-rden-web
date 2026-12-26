# Checklist de Pruebas Funcionales y QA — NÓRDEN

Usa esta guía para revisar que todo funcione correctamente antes de publicar en tu portafolio.

## 1. Navegación y rutas
- [ ] Inicio (`/`) carga correctamente con hero, destacados, editorial, materiales, outfits y manifiesto.
- [ ] Catálogo (`/coleccion`) muestra los 10 ítems de Cápsula 01.
- [ ] Ficha de producto (`/producto/:slug`) abre correctamente desde Inicio, Catálogo y Buscador.
- [ ] Páginas institucionales (`/capsula-01`, `/guia-de-tallas`, `/nosotros`, `/contacto`, `/preguntas-frecuentes`, `/envios-y-devoluciones`, `/privacidad`, `/terminos`) cargan sin errores.
- [ ] Ruta inexistente (ej. `/no-existe`) muestra la página **404**.

## 2. Filtros y buscador
- [ ] Modal de búsqueda (`SearchModal`) filtra en vivo y se cierra con la tecla `Esc`.
- [ ] En `/coleccion`, los filtros de búsqueda, categoría, talla, color y ordenamiento por precio funcionan combinados.
- [ ] Botón **Limpiar filtros** restablece el catálogo completo.

## 3. Ficha de producto y carrito
- [ ] La galería permite cambiar de miniatura y ampliar/restaurar zoom.
- [ ] En prendas que requieren talla, el botón **Añadir al carrito** muestra alerta si no se ha elegido talla.
- [ ] Al añadir productos, el contador del header se actualiza y persiste al recargar la página (`localStorage`).
- [ ] En `/carrito`, se puede aumentar/disminuir cantidad, cambiar talla/color, eliminar una línea y vaciar la bolsa.

## 4. Checkout demostrativo y formularios
- [ ] En `/checkout`, la validación impide avanzar con campos obligatorios vacíos o correo inválido.
- [ ] Al confirmar, se genera un código simulado `NRD-DEMO-XXXXXX` y se vacía el carrito.
- [ ] En `/contacto`, el formulario valida campos y muestra confirmación simulada.

## 5. Responsive, Accesibilidad y SEO
- [ ] Sin desbordamiento horizontal en móvil (375 px), tablet (768 px) y escritorio (1280+ px).
- [ ] Al presionar `Tab` al inicio del sitio aparece el enlace **«Saltar al contenido principal»**.
- [ ] El título de la pestaña del navegador (`document.title`) cambia según la ruta visitada.
- [ ] Archivos `public/robots.txt` y `public/sitemap.xml` presentes.
