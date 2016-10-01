Cambios realizados

- Punto central del mapa, en la parte de initialize map
  - Archivo themes/mombacho/static/js/public-transport.js
  - Se pueden obtener las coordenadas a partir de OSM, haciendo zoom a la zona y tomando la URL
- Encontrar las rutas de la zona http://overpass-turbo.eu/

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