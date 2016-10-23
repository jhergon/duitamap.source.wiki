Etapas para crear pagina

# Creación repositorio para destino de website

- Se puede crear una organización para que se pueda publicar en un subdominio.
- Crear un repositorio para la página destino con el nombre .github.io. Si es una organización llamada myorg, entonces crear un repositorio llamado:
  - myorg.github.io
  - En el momento de crear el repositorio, crear el archivo README, con cualquier contenido.

# Repositorio source

- Clonar xamanu/mapanica-rutas en un nuevo repositorio o crear un branch en uno ya clonado.
  - También se puede clonar este repositorio directamente.
  - Si se creó una organización, crear el repositorio llamado
    - myorg.github.io-source
- Definir el punto central del mapa con su zoom, en la parte de initialize map
  - Se pueden obtener las coordenadas a partir de OSM, haciendo zoom a la zona de interes y tomar los valores de la URL
  - Archivo themes/mombacho/static/js/public-transport.js
    - Línea 39: center: [5.829,-73.029],
    - Ajustar el zoom en la línea siguiente.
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
  - Renombrar el archivo

````
mv export.geojson allRoutes.geojson
````

  - Con el archivo generado, se hace un filtrado para sacar las rutas de la zona
    - Esta parte se puede filtrar mas, para solo obtener las rutas que están más mapeadas, por ejemplo de mas de 5 KM

````
grep name allRoutes.geojson | sort | uniq > routesNames
````

  - Editar el archivo y dejar solo las rutas

````
awk -F: '{print $2}' routesNames | awk -F\" '{print $2}'
````

  - También se puede editar por medio de los códigos

````
grep 'name\|ref\|route' allRoutes.geojson > routesCodes
````

  - Tomar los codigos de las rutas

# Index.html

- Editar el archivo index.html
  - themes/mombacho/templates/index.html
  - Buscar el area donde estan las rutas, alrededor de la linea 83
  - Borrar las rutas existentes, 45 lineas (hasta las 127), dejando una de ejemplo
  - Adicionar tantas lineas como rutas nuevas
  - Cambiar los nombres y los archivos a las nuevas rutas
    - Poner el id, el nombre del link y el nombre del archivo.
    - Hay varios tipos de rutas (color): lines-northern, lines-principal, lines-eastern, lines-western, lines-central, lines-southern
    - Si no se sabe seleccionar el tipo de ruta, dejar todas en principal.
    - Ademas, hay una opcion bus-line-link-double

# Personalizacion Web

En el archivo themes/mombacho/templates/partial/header.html cambiar el nombre de la pagina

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
- Cambiar el nombre del archivo exportado (export.geojson) al nombre de ruta XX-1.geojson.
- Normalmente una ruta es en ambos sentidos, por lo que el sentido opuesto se guarda con XX-2.geojson
- Revisar que todos los archivos GeoJSON tienen los valores necesarios, bajo features.properties.@relations.reltags:
  - from
  - ref
  - operator
  - to
    - Para corregir esto se puede modificar el archivo, pero aun mejor modificar OpenStreetMap para que futuras importanciones traigan la modificacion.

# Libreria public-transport.js

- Esta librería tiene todo el secreto para publicar las rutas. Se debe remplazar la de Mapanica por del repositorio, para que acepte GeoJSON generados por OverPass turbo.
  - No es necesario si se clona este repositorio

# Generar sitio

- Ubicarse en el directorio root del proyecto
- Modificar el archivo pelicanconf.py
  - Indicar en este archivo la ruta del sitio, por ejemplo SITEURL = 'https://jhergon.github.io'
  - Cambiar el nombre del subtitulo
- Ejecutar pelican
- Tomar todo lo del directorio output y publicarlo

# Publicacion automatica

- Configurar Travis-CI para que pueda acceder al repositorio. Si es una organización nueva, será necesario otorgarle permisos
  - https://travis-ci.org/profile/angoca
- Generar un archivo .travis.yml como el del repositorio
- Generar un token en GitHub: https://github.com/settings/tokens
  - Seleccionar public repo
- Desde una consola con travis generar el token de Travis, copiando la informacion de GitHub.

  travis encrypt GH_TOKEN=XXXXX

  - Seguir la instrucciones de https://gist.github.com/vidavidorra/548ffbcdae99d752da02
- Crear un archivo deploy.sh como el del repositorio
  - Cambiar el repositorio destino en la variable TARGET
- Crear un archivo requirement.txt igual del del repositorio

# Mas información

Para más información se puede ver:

* https://github.com/BogoMap/bogomap.github.io-source/wiki
* https://github.com/xamanu/mapanica-rutas