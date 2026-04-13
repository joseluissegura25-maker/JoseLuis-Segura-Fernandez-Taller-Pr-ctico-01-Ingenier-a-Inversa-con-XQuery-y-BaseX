# JoseLuis-Segura-Fernandez-Taller-Pr-ctico-01-Ingenier-a-Inversa-con-XQuery-y-BaseX

for $libro in /biblioteca/libro
let $titulo := data ($libro/titulo), $precio := data($libro/precio)
where $libro/@categoria = "programacion" and 
number ($libro/precio)>30 
order by $libro/titulo descending
return <resultado>titulo: ($titulo) - precio:($precio)</resultado>

Para el primer reto primero he usado el where para que busque solo en la categoria de programacion, despues el number libro/precio >30 es para buscar los libros solo de mas de 30 euros y por ultimo el order by titulo descending para mostrarlos ordenados de la Z a la A por eso es descendente
