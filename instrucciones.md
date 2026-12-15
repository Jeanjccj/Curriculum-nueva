# Prompt de Diseño de Currículum (Solo Estilo y Maquetación)

Crea una plantilla de currículum en un único archivo HTML con CSS integrado (formato A4 listo para exportar a PDF sin márgenes y con `@media print`) que reproduzca fielmente el diseño, la estructura y la estética visual de la página adjunta, utilizando **únicamente marcadores de posición (`[NOMBRE]`, `[PUESTO]`, `[TEXTO]`, etc.)** y sin copiar datos reales.

## Estilo Visual y Paleta
- **Fondo y superficie:** Hoja blanca limpia (`#FFFFFF`) sobre fondo gris suave (`#EFEFEF`) en vista de pantalla.
- **Tipografía:** Sans-serif clásica y limpia (`Arial`, `Helvetica Neue` o `Inter`), de alta legibilidad, con jerarquía clara mediante tamaño, peso y mayúsculas.
- **Colores:** Predominio de negro/gris oscuro para textos y títulos, grises neutros para subtítulos o metadatos, y líneas sutiles (`1px solid`) para separar secciones cuando sea necesario.

## Estructura y Disposición
1. **Cabecera superior:**
   - Columna o bloque izquierdo superior con espacio reservado para **fotografía de retrato** (`[FOTO]`) en formato vertical/carnet, con bordes rectos o ligeramente definidos.
   - Bloque principal de identidad con **Nombre en mayúsculas y negrita**, **línea de roles/perfiles separados por barra vertical (`|`)**, **datos de contacto y ubicación en una sola línea compacta**, y una **línea de estado/disponibilidad** debajo.
2. **Sección Perfil Profesional:**
   - Título de sección en **mayúsculas y negrita** con subrayado o línea divisoria inferior.
   - Párrafo introductorio corrido, justificado o alineado a la izquierda, con interlineado cómodo.
3. **Sección Experiencia Profesional:**
   - Título de sección en **mayúsculas y negrita** con línea inferior.
   - Cada entrada estructurada con:
     - **Fila superior:** Cargo/puesto en negrita a la izquierda y empresa/entidad a la derecha.
     - **Fila secundaria:** Ciudad/país a la izquierda y periodo/duración a la derecha.
     - **Lista de viñetas (`•`)** con logros o funciones concisas de una línea.
4. **Sección Formación Académica:**
   - Título de sección en **mayúsculas y negrita** con línea inferior.
   - Cada formación en una fila limpia con **título** a la izquierda, **institución** en el centro/derecha y **año o estado ("En curso")** alineado a la derecha.
5. **Sección Competencias:**
   - Título de sección en **mayúsculas y negrita** con línea inferior.
   - Competencias dispuestas de forma continua o en flujo horizontal separadas por espacios o puntos, sin recuadros pesados.
6. **Sección Idiomas:**
   - Título de sección en **mayúsculas y negrita** con línea inferior.
   - Idiomas y niveles en una sola línea horizontal separados por barra vertical (`|`).

## Reglas Estrictas
- **Solo diseño y estructura:** No incluyas nombres, correos, teléfonos, ciudades, empresas, universidades ni fechas reales del documento original; usa únicamente placeholders genéricos.
- **Ajuste a 1 página A4:** Mantén espaciados, márgenes y tamaños de fuente equilibrados para que todo el contenido quepa en una sola hoja A4 al imprimir o guardar como PDF.