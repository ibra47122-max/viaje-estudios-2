He usado los siguientes comandos:
   - docker build -t "viaje-estudio:1" para crear la imagen de aplicacion web
   - docker network create mi-red-viaje para crear la red interna
   - docker run -d --network mi-red-viaje --name app-viaje-2 -p 8080:8000 viaje-estudio:1 para iniciar el contenedor
   - docker run -d --name nginx_proxy \
      --network webnet \
      -p 8080:80 \
      -v "$(pwd)/nginx/default.conf":/etc/nginx/conf.d/default.conf:ro \
      nginx:1.27-alpine para iniciar el servidor web nginx 



1.Imagen de la pagina funcionando
![Foto pagina](captura.png)

- Flask no se expone directamente ya no que sabria gestionar las solicitudes http, por ello se tiene que ejecutar algun servidor
de aplicacion (gunicorn) como intermediario. Nginx se encarga de gestionar las solicitudes http entre otras funciones como balanceo
de carga...

