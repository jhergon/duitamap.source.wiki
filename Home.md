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