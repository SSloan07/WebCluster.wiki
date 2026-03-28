Welcome to the WebCluster wiki!
Here we will publish some content about our project which is a web cluster. 

# Research Sources

## About Web Clustering

- [IBM - Introduction to Clusters](https://www.ibm.com/docs/es/was-zos/9.0.5?topic=servers-introduction-clusters)
- [Basic concepts Video - Web Cluster](https://youtu.be/8BBDxzJL6fY?si=7ZUVWCbUhsDIAdXa)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- [UNIX Network Programming, Volume 1, Third Edition, The Sockets Networking API.pdf](https://github.com/user-attachments/files/26326760/UNIX.Network.Programming.Volume.1.Third.Edition.The.Sockets.Networking.API.pdf)
- [RFC 9112-http documentation](https://www-rfc--editor-org.translate.goog/rfc/rfc9112.html?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc)

## About HTTP 1.1

# Initial requirements

<h1>Documento de Requerimientos — Web Cluster en C</h1>
<p><strong>Proyecto:</strong> Mini Web Cluster (Inspirado en Apache/Nginx)<br>
<strong>Versión:</strong> 1.0 — MVP<br>
<strong>Fecha:</strong> Marzo 2026<br>
<strong>Protocolo objetivo:</strong> HTTP/1.1 (subconjunto funcional)</p>
<hr>
<h2>1. Descripción General</h2>
<p>El sistema consiste en una <strong>aplicación única escrita en C</strong> (sin librerías externas de terceros) que, según su archivo de configuración, se ejecuta en uno de dos modos:</p>
<ul>
<li><strong>Web Server:</strong> Sirve archivos estáticos y maneja múltiples conexiones concurrentes mediante un thread pool basado en pthreads.</li>
<li><strong>Reverse Proxy:</strong> Recibe peticiones de clientes y las distribuye entre uno o más web servers backend utilizando el algoritmo de balanceo Round Robin.</li>
</ul>
<p>El conjunto de una instancia de reverse proxy y múltiples instancias de web server conforman el <strong>web cluster</strong>.</p>
<hr>
<h2>2. Alcance</h2>
<h3>2.1 Dentro del Alcance</h3>
<ul>
<li>Servidor TCP construido desde cero con la API de sockets POSIX.</li>
<li>Parser HTTP/1.1 mínimo viable (métodos GET y HEAD).</li>
<li>Servir archivos estáticos desde un directorio raíz configurable.</li>
<li>Concurrencia mediante thread pool con pthreads.</li>
<li>Reverse proxy con reenvío de peticiones a backends.</li>
<li>Balanceo de carga Round Robin.</li>
<li>Archivo de configuración simple para definir el modo de operación y parámetros.</li>
<li>Logging básico a stdout/stderr.</li>
</ul>
<h3>2.2 Fuera del Alcance (MVP)</h3>
<ul>
<li>Soporte para HTTPS/TLS.</li>
<li>Métodos HTTP distintos a GET y HEAD (POST, PUT, DELETE, etc.).</li>
<li>HTTP/2 o HTTP/3.</li>
<li>Contenido dinámico (CGI, FastCGI, scripts).</li>
<li>Caching en el proxy.</li>
<li>Compresión (gzip, deflate).</li>
<li>Autenticación o control de acceso.</li>
<li>Interfaz gráfica de administración.</li>
<li>Soporte para sistemas operativos distintos a Linux.</li>
</ul>
<hr>
<h2>3. Requerimientos Funcionales</h2>
<h3>3.1 Configuración General</h3>

ID | Requerimiento | Prioridad
-- | -- | --
RF-01 | El sistema debe leer un archivo de configuración al iniciar que determine su modo de operación (webserver o proxy). | Alta
RF-02 | El archivo de configuración debe permitir especificar el puerto de escucha. | Alta
RF-03 | Si el archivo de configuración no existe, tiene errores de sintaxis o contiene valores inválidos, el sistema debe imprimir un mensaje de error descriptivo y terminar con un código de salida distinto de cero. | Alta
RF-04 | El sistema debe aceptar la ruta del archivo de configuración como argumento de línea de comandos (ejemplo: ./webcluster -c /ruta/config.conf). | Alta