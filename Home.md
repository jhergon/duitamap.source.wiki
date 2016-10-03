Etapas para crear pagina

- Clonar xamanu/mapanica-rutas en un nuevo repositorio o crear un branch en uno ya clonado
- Definir el punto central del mapa, en la parte de initialize map
  - Archivo themes/mombacho/static/js/public-transport.js
  - Se pueden obtener las coordenadas a partir de OSM, haciendo zoom a la zona de interes y tomar los valores de la URL
- Encontrar las rutas de la zona http://overpass-turbo.eu/
  - Ejecutar el siguiente query en OverPass-QL

````
/* Explicitly the bus routes */
(
  .c;
  relation
    [route=bus]
    
  ({{bbox}});
  way(r);
  node(w);
);
out meta;
````

  - Seleccionar Export y guardar el archivo
  - Con el archivo generado, se hace un filtrado para sacar las rutas de la zona
    - Esta parte se puede filtrar mas, para solo obtener las rutas que estan mas mapeadas, por ejemplo de mas de 5 KM

````
grep name rutasDuitama.geojson | sort | uniq > names
````

  - Editar el archivo y dejar solo las rutas

````
awk -F: '{print $2}' rutas | awk -F\" '{print $2}'
````

  - Tomar los codigos de las rutas

# Index.html

- Editar el archivo index.html
  - themes/mombacho/templates/index.html
  - Buscar el area donde estan las rutas, alrededor de la linea 83
  - Borrar las rutas existentes, 45 lineas (hasta las 127), dejando una de ejemplo
  - Adicionar tantas lineas como rutas nuevas
  - Cambiar los nombres y los archivos a las nuevas rutas
    - Hay varios tipos de rutas: lines-northern, lines-principal, lines-eastern, lines-western, lines-central, lines-southern
    - Si no se sabe seleccionar, dejar todas en principal.
    - Ademas, hay una opcion bus-line-link-double
    - Poner el id, el nombre del link y el nombre del archivo.

# Archivos GeoJSON

- En OverPass Turbo, hacer la siguiente busqueda por cada ruta. Suponiendo que la ruta comienza con A1, hacer la busqueda con "A1 ". Buscar cada sentido (ida y despues vuelta)

````
/* Explicitly the bus routes */
(
  .c;
  relation
    [route=bus]
  [name~"^A1 "]
    
  ({{bbox}});
  way(r);
  node(w);
);
out meta;
````

- Mas informacion de OverPass QL http://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL
- Una vez se ha obtenido una ruta en un sentido, guardarla por medio de Export, y seleccionar GeoJSON.
- Mover el archivo geojson a extra/data y ponerle como nombre el codigo de la ruta.
- Revisar que todos los archivos GeoJSON tienen los valores necesarios, bajo features.properties.@relations.reltags:
  - from
  - ref
  - operator
  - to
    - Para corregir esto se puede modificar el archivo, pero aun mejor modificar OpenStreetMap para que futuras importanciones traigan la modificacion.

# Generar sitio

- Ubicarse en el directorio root del proyecto
- Ejecutar pelican
- Tomar todo lo del directorio output y publicarlo

# Generar Token para push automatico
- Seguir la instrucciones de https://gist.github.com/vidavidorra/548ffbcdae99d752da02
- Al crear el token que tenga la opcion public repo