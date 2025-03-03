<html>
<body>
<!--StartFragment--><html><head></head><body><p>Aquí tienes la documentación de los filtros actualizada según tu estructura, donde los filtros deben ir dentro de un array <code inline="">filters[]</code>, mientras que la paginación, orden y ordenamiento pueden ir de manera independiente.</p>
<hr>
<h2>📌 <strong>Filtros disponibles en los endpoints <code inline="">index</code></strong></h2>
<p>Los endpoints <code inline="">GET /api/v1/authors</code> y <code inline="">GET /api/v1/books</code> permiten aplicar filtros dinámicos utilizando la palabra reservada <code inline="">filters[]</code>.</p>
<h3>📚 <strong>Filtros para Libros (<code inline="">GET /api/v1/books</code>)</strong></h3>

Parámetro | Tipo | Descripción
-- | -- | --
filters[title] | string | Filtra libros por título (coincidencia exacta o parcial)
filters[isbn] | string | Filtra libros por número ISBN
filters[author_id] | integer | Filtra libros por el ID del autor
filters[created_at] | date | Filtra libros creados en una fecha específica (formato YYYY-MM-DD)


<p>📌 <strong>Ejemplo de uso:</strong></p>
<pre><code>GET /api/v1/books?filters[author_id]=3&amp;filters[created_at]=2024-01-01&amp;sort_by=title&amp;order=desc&amp;per_page=10&amp;page=2
</code></pre>
<p>📌 <strong>Descripción:</strong></p>
<ul>
<li>Filtra libros escritos por el autor con ID <code inline="">3</code>, creados el <code inline="">2024-01-01</code>.</li>
<li>Ordena los resultados por <code inline="">title</code> en orden <code inline="">desc</code>.</li>
<li>Muestra <code inline="">10</code> resultados por página en la página <code inline="">2</code>.</li>
</ul>
<hr>
<p>🔹 <strong>Notas:</strong></p>
<ul>
<li>Se pueden combinar múltiples filtros dentro de <code inline="">filters[]</code>.</li>
<li>Si no se especifica <code inline="">sort_by</code> o <code inline="">order</code>, el orden por defecto es <code inline="">created_at</code> en <code inline="">desc</code>.</li>
<li>La paginación (<code inline="">per_page</code>, <code inline="">page</code>), orden (<code inline="">sort_by</code>) y dirección (<code inline="">order</code>) no requieren <code inline="">filters[]</code>.</li>
</ul>
<hr>
<p>Esto ya está listo para la wiki de tu API. Si necesitas más ajustes, dime y lo adaptamos. 🚀</p></body></html><!--EndFragment-->
</body>
</html>