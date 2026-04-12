# TP1 - HTTP
**Materia:** Programación y Servicios Web  
**Carrera:** Analista Programador Universitario  
**Facultad de  Ingeniería - Universidad Nacional de Jujuy**

---

## Ejercicio 1 - Video sobre HTTP/2 y HTTP/3

<a href="https://www.youtube.com/watch?v=a-sBfyiXysI" target="_blank">
  <img src="https://img.youtube.com/vi/a-sBfyiXysI/0.jpg" alt="HTTP/2 y HTTP/3 explicado"/>
</a>

> Este video explica de forma clara y concisa las principales novedades del protocolo HTTP en sus versiones 2 y 3, incluyendo multiplexación, compresión de cabeceras, y el uso de QUIC en HTTP/3.

---

## Ejercicio 2 - Sitios web según versión de protocolo HTTP


### HTTP/1.1

#### example.com
![example.com](img/protocols/http1/example.png)

#### info.cern.ch
![info.cern.ch](img/protocols/http1/info.cern.ch.png)

#### iana.org
![iana.org](img/protocols/http1/iana.png)

#### neverssl.com
![neverssl.com](img/protocols/http1/neverssl.png)

---

### HTTP/2

#### google.com
![google.com](img/protocols/http2/google.png)

#### github.com
![github.com](img/protocols/http2/github.png)

#### wikipedia.org
![wikipedia.org](img/protocols/http2/wikipedia.png)

#### cloudflare.com
![cloudflare.com](img/protocols/http2/cloudflare.png)

---

### HTTP/3

#### youtube.com
![youtube.com](img/protocols/http3/youtube.png)

#### facebook.com
![facebook.com](img/protocols/http3/facebook.png)

#### dash.cloudflare.com
![dash.cloudflare.com](img/protocols/http3/dash.cloudflare.png)

---

## Ejercicio 3 - Peticiones HTTP POST

### ¿Cuál es la estructura de una petición HTTP?
 
Una petición HTTP está compuesta por tres partes:
```
POST /post HTTP/2                          ← Línea de solicitud (método, ruta, versión)
Host: httpbin.org                          ← Cabeceras (Headers)
Content-Type: application/x-www-form-urlencoded
Content-Length: 137
Accept: text/html
...
 
custname=naim&custel=222&size=medium...    ← Cuerpo (Body)
```
 
**¿En qué parte viajan los datos del formulario?**  
Los datos ingresados en un formulario con `method="POST"` viajan en el **cuerpo (Body)** de la petición HTTP, a diferencia del método GET donde los datos viajan visibles en la URL. 
 
---
 
### httpbin.org/forms/post
 
Formulario de prueba clásico. Los datos viajan como `application/x-www-form-urlencoded`.
 
**Encabezados de la petición:**  
![httpbin header](img/request/httpbin-header.png)
 
**Datos enviados (Payload):**  
![httpbin payload](img/request/httpbin-payload.png)
 
---
 
### mercadolibre.com.ar (Login)
 
Formulario de inicio de sesión. Los datos viajan en formato **JSON** junto con tokens de seguridad.
 
**Encabezados de la petición:**  
![mercadolibre header](img/request/mercado-libre-header.png)
 
**Datos enviados (Payload):**  
![mercadolibre payload](img/request/mercado-libre-payload.png)
 
---
 
### accounts.google.com (Login)
 
Formulario de inicio de sesión de Google. Utiliza **HTTP/3** y envía datos en formato JSON con información adicional del cliente.
 
**Encabezados de la petición:**  
![google header](img/request/google-header.png)
 
**Datos enviados (Payload):**  
![google payload](img/request/google-payload.png)
 
---

## Ejercicio 4 - Servidor Web con HTTPS y HTTP/2
Se implementó un servidor web Nginx en una máquina local con HTTPS habilitado mediante un certificado autofirmado y el protocolo HTTP/2 activo.
1. Instalación de Nginx y OpenSSL:
```bash
sudo pacman -s nginx openssl
sudo systemctl start nginx
sudo systemctl enable nginx
```
2. Generación del certificado autofirmado:
```bash

sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/nginx.key \
  -out /etc/nginx/ssl/nginx.crt
```
3. Creación del archivo home.html con datos personales del alumno en `/usr/share/nginx/html/home.html`.
4. Configuración de Nginx en /etc/nginx/nginx.conf:
``` nginx
events {
    worker_connections 1024;
}

http {
    include mime.types;
    default_type application/octet-stream;

    server {
        listen 443 ssl;
        http2 on;                          # Habilita HTTP/2

        server_name localhost;

        ssl_certificate     /etc/nginx/ssl/nginx.crt;
        ssl_certificate_key /etc/nginx/ssl/nginx.key;

        ssl_protocols TLSv1.2 TLSv1.3;

        root /usr/share/nginx/html;
        index home.html;

        location / {
            try_files $uri $uri/ =404;
        }
    }

    server {
        listen 80;
        server_name localhost;
        return 301 https://$host$request_uri;  # Redirige HTTP → HTTPS
    }
}
```

Para habilitar HTTP/2 es la directiva `http2 on` dentro del bloque server que escucha en el puerto 443 con SSL. Sin esta línea usaría HTTP/1.1

## Resultado
Página home.html servida por Nginx con protocolo h2
![pagina home](./img/server/home-browser.png) 
---
DevTools mostrando protocolo h2
![DevTools](./img/server/devtools-browser.png) 
---
Acceso desde dispositivo móvil en la misma red:
![home phone](./img/server/phone-browser.jpeg) 
---

### Video demostrativo
<a href="https://youtu.be/3ghOHCLPUNA" target="_blank">
  <img src="https://img.youtube.com/vi/3ghOHCLPUNA/0.jpg" alt="Demo servidor Nginx con HTTP/2"/>
</a>
