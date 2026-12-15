# Tomcat: Integración Tomcat + Servidor web

El objetivo de esta práctica es integrar el servidor de aplicaciones _Apache Tomcat_ con el servidor web **Apache HTTP Server**, de manera que _Apache_ reciba las peticiones **HTTP** de los clientes y las redirija a _Tomcat_ mediante un proxy inverso.

La arquitectura será la siguiente:
* Cliente / Navegador
* Petición HTTP
* Apache HTTP Server
* Puerto 80, Proxy inverso
* ProxyPass
* Apache Tomcat
* Puerto 8080, Aplicación web

Utilizaremos un proxy inverso con **mod_proxy**, una alternativa sencilla y habitual frente al conector **AJP**.

## 1. Instalación de Apache

En primer lugar, actualizamos los repositorios de la máquina virtual:

```bash
sudo apt update
```

Instalamos _Apache_:

```bash
sudo apt install apache2 -y
```

