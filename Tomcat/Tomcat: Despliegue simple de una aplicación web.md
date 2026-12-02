# Tomcat: Despliegue simple de una aplicación web

En esta práctica se va a trabajar con el despliegue de aplicaciones web en **_Apache Tomcat_** mediante **archivos WAR (Web Application Archive)**. Para ello, vamos a crear una aplicación sencilla que mostrará un mensaje de bienvenida, se empaquetará en formato **WAR** y se copiará al directorio webapps de **_Tomcat_**.

A lo largo de la actividad se observará cómo **_Tomcat_** detecta y despliega automáticamente la aplicación, explicando los pasos que realiza internamente para ponerla en funcionamiento. Finalmente, se accederá a la aplicación desde un navegador web para comprobar que el despliegue se ha realizado correctamente y se recogerán capturas de pantalla como evidencia del proceso.

## 1. **¿Qué es un archivo WAR?**

Un **archivo WAR (Web Application Archive)** es un paquete que contiene todos los elementos necesarios para desplegar una aplicación web Java en un servidor de aplicaciones como Apache Tomcat.

Su funcionamiento es parecido al de un **archivo ZIP**, ya que agrupa diferentes archivos y carpetas en un único paquete, pero utiliza una estructura específica para las aplicaciones web **Java**.

Entre los elementos que puede contener encontramos:

* **Archivos JSP**, utilizados para generar páginas web dinámicas.
* **Archivos HTML**, **CSS** y **JavaScript**.
* La carpeta **WEB-INF**, que almacena archivos internos de la aplicación.
* El archivo **`web.xml`**, utilizado para configurar determinados aspectos de la aplicación.
* Clases **Java** y **bibliotecas** necesarias para su funcionamiento.

**_Tomcat_** utiliza estos archivos para preparar, desplegar y ejecutar la aplicación web.

## 2. **Creación de la aplicación web**

Para realizar esta práctica se ha creado una aplicación web sencilla llamada `holamundo`, cuyo objetivo es mostrar un mensaje de bienvenida en el navegador.

En lugar de descargar un **archivo WAR** externo, se ha optado por crear una aplicación propia para comprender mejor el proceso de empaquetado y despliegue.

### 2.1. **Creación de la estructura de directorios**

En primer lugar, se crea la carpeta principal de la aplicación y su correspondiente directorio WEB-INF.

```bash
mkdir -p ~/holamundo/WEB-INF
```

<img width="626" height="85" alt="NANO Y MKDIR primera mitad" src="https://github.com/user-attachments/assets/af615c46-314e-4cbe-b0fb-2381c4794182" />

La estructura inicial queda de la siguiente manera:

```text

holamundo/

└── WEB-INF/
```

La carpeta **WEB-INF** contiene los archivos internos de configuración de la aplicación y no es accesible directamente desde el navegador.

### 2.2. **Creación de la página JSP**

A continuación, vamos a crear el archivo **index.jsp**, que será la página principal de nuestra aplicación.

```bash
nano ~/holamundo/index.jsp
```

<img width="626" height="69" alt="NANO Y MKDIR segunda mitad" src="https://github.com/user-attachments/assets/2cebe316-4c0b-4d7b-b3f8-aa1acc3a1ee3" />

Se introduce el siguiente contenido:

```jsp

<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<%@ page import="java.time.LocalDateTime" %>
<%@ page import="java.time.format.DateTimeFormatter" %>

<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Mi primera aplicación web - Tomcat</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #172554, #2563eb);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 30px;
        }

        .contenedor {
            background: white;
            max-width: 750px;
            width: 100%;
            padding: 45px;
            border-radius: 18px;
            box-shadow: 0 10px 35px rgba(0, 0, 0, 0.25);
            text-align: center;
        }

        .etiqueta {
            display: inline-block;
            background: #dbeafe;
            color: #1d4ed8;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: bold;
            margin-bottom: 20px;
        }

        h1 {
            color: #172554;
            font-size: 34px;
            margin-bottom: 15px;
        }

        .descripcion {
            color: #64748b;
            font-size: 16px;
            line-height: 1.7;
            margin-bottom: 30px;
        }

        .tarjeta {
            background: #f1f5f9;
            border-radius: 12px;
            padding: 22px;
            margin-bottom: 25px;
        }

        .tarjeta h2 {
            color: #1e40af;
            font-size: 20px;
            margin-bottom: 12px;
        }

        .tarjeta p {
            color: #475569;
            line-height: 1.7;
        }

        .estado {
            color: #15803d;
            font-weight: bold;
            margin-top: 15px;
        }

        .fecha {
            color: #64748b;
            font-size: 13px;
            margin-top: 25px;
        }

        footer {
            border-top: 1px solid #e2e8f0;
            padding-top: 20px;
            margin-top: 25px;
            color: #94a3b8;
            font-size: 13px;
        }
    </style>
</head>

<body>

    <div class="contenedor">

        <span class="etiqueta">MI PRIMER DESPLIEGUE WEB</span>

        <h1>¡Hola, mundo!</h1>

        <p class="descripcion">
            ¡Bienvenido a mi primera aplicación web desplegada
            en Apache Tomcat!
            Esta página forma parte de una práctica de administración
            y configuración de servidores web.
        </p>

        <div class="tarjeta">

            <h2>Sobre esta aplicación</h2>

            <p>
                Esta aplicación ha sido desarrollada utilizando
                JavaServer Pages (JSP) y HTML, y empaquetada
                en un archivo WAR para su despliegue en Tomcat.
            </p>

            <p class="estado">
                ✓ Aplicación desplegada correctamente
            </p>

        </div>

        <div class="tarjeta">

            <h2>Información del servidor</h2>

            <p><strong>Servidor:</strong> Apache Tomcat 10</p>

            <p><strong>Tecnología:</strong> JavaServer Pages (JSP)</p>

            <p><strong>Tipo de archivo:</strong> WAR</p>

            <p><strong>Directorio:</strong> webapps</p>

        </div>

        <p class="fecha">
            Página generada el:
            <%= LocalDateTime.now().format(
                DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss")
            ) %>
        </p>

        <footer>
            Práctica de despliegue de aplicaciones web
            · Unidad 4 · Apache Tomcat
        </footer>

    </div>

</body>
</html>

```

<img width="1919" height="1022" alt="HTML Y CSS" src="https://github.com/user-attachments/assets/2f31c817-3537-4864-91b3-930d794b543d" />

Este archivo contiene una página web sencilla que muestra un mensaje de bienvenida.

Aunque se utiliza la extensión **.jsp**, en este ejemplo no se han incluido instrucciones **JSP dinámicas**. **_Tomcat_** igualmente puede procesarlo como una página **JSP**.

## 3. **Generación del archivo WAR**

Una vez creada la aplicación, es necesario empaquetar todos sus archivos en un único **archivo WAR** para que **_Tomcat_** pueda desplegarla.

Para ello, se utiliza la herramienta **zip**.

Si no está instalada, se puede instalar mediante:

```bash
sudo apt install zip
```

<img width="899" height="844" alt="INSTALL Y ERROR" src="https://github.com/user-attachments/assets/3dba78c3-0da4-45da-8da5-e4da72bdb460" />

<img width="874" height="314" alt="INSTALL CORRECTO" src="https://github.com/user-attachments/assets/b6066eaf-b8c5-4040-8df9-085a134c5fba" />

Después, se accede al directorio de la aplicación y se genera el paquete:

```bash
cd ~/holamundo
zip -r ~/holamundo.war .
```

<img width="685" height="129" alt="CD Y ZIP" src="https://github.com/user-attachments/assets/9241edec-0ecb-4827-9568-77563a92c46f" />

<img width="887" height="249" alt="ls y sudo cp" src="https://github.com/user-attachments/assets/84cc371c-7625-495a-a80e-9e0ec2287e2d" />
<img width="887" height="249" alt="ls y sudo cp" src="https://github.com/user-attachments/assets/8c1eb146-d184-4ba9-a784-16fe9075c409" />

El comando realiza las siguientes operaciones:

* **zip:** ejecuta la herramienta de compresión.
* **-r:** indica que debe incluir también los directorios y su contenido.
* **~/holamundo.war:** establece el nombre y la ubicación del archivo generado.
* **.:** indica que se deben incluir todos los elementos del directorio actual.

Una vez ejecutado, se obtiene el archivo:

```text
holamundo.war
```

Este archivo contiene la aplicación web preparada para ser desplegada en **_Tomcat_**.

## 4. **Despliegue del archivo WAR en Tomcat**

Con el **archivo WAR** generado, el siguiente paso consiste en copiarlo al directorio de aplicaciones de **_Tomcat_**.

En una instalación de **_Tomcat 10_** realizada mediante los paquetes de **Ubuntu**, el directorio habitual es:

```text
/var/lib/tomcat10/webapps/
```

Para copiar el archivo se utiliza el siguiente comando:

```bash
sudo cp ~/holamundo.war /var/lib/tomcat10/webapps/
```

<img width="887" height="249" alt="ls y sudo cp" src="https://github.com/user-attachments/assets/500bb758-afa4-4b61-b427-416183d309b1" />

**_Tomcat_** dispone de un mecanismo de despliegue automático que supervisa el directorio **webapps**.
Cuando detecta un nuevo **archivo WAR**, inicia su proceso de despliegue sin necesidad de realizar manualmente una instalación desde el servidor.

## 5. **Proceso de despliegue automático de Tomcat**

Esta es una de las partes más importantes de la práctica, ya que permite comprender qué sucede internamente cuando se introduce un **archivo WAR** en el directorio **webapps**.
**_Tomcat_** realiza diferentes operaciones para preparar la aplicación y dejarla disponible para los usuarios.

Las principales fases del proceso son las siguientes:

### 1. **Detección del archivo WAR**

**_Tomcat_** supervisa el directorio webapps mediante su mecanismo de despliegue automático.
Cuando detecta un nuevo **archivo WAR**, identifica que existe una aplicación web que debe desplegarse.

### 2. **Descompresión del archivo**

**_Tomcat_** extrae el contenido del **archivo WAR** y crea un directorio con el mismo nombre.
En este caso, genera la carpeta **holamundo**, que contiene los archivos de nuestra aplicación.

### 3. **Lectura de la estructura de la aplicación**

**_Tomcat_** examina los archivos y directorios que forman parte de la aplicación.
Entre ellos se encuentran las páginas **JSP**, los recursos estáticos y la carpeta **WEB-INF**.
También puede leer el **archivo `WEB-INF/web.xml`** si existe, para obtener información sobre la configuración de la aplicación.

### 4. **Creación y configuración del contexto**

**_Tomcat_** crea el contexto de la aplicación web y prepara los recursos necesarios para su funcionamiento.
También configura los componentes internos que necesita para gestionar las peticiones **HTTP**.

### 5. **Preparación de las páginas JSP**

Cuando se solicita una página **JSP** por primera vez, el motor **Jasper** de **_Tomcat_** se encarga de traducirla a código **Java** y compilarla a un **servlet**, si es necesario.
Este **servlet** será el encargado de generar la respuesta que recibirá el navegador.

### 6. **Aplicación disponible**

Una vez finalizado correctamente el despliegue, la aplicación queda disponible para recibir peticiones **HTTP**.
En nuestro caso, se podrá acceder a ella mediante la dirección:

```text
http://localhost:8080/holamundo/
```

<img width="1919" height="1031" alt="localhost8080" src="https://github.com/user-attachments/assets/43e1bfc8-0cdc-4e54-983c-6c2600504cd5" />

Por tanto, el despliegue automático permite instalar aplicaciones web simplemente copiando sus **archivos WAR** al directorio correspondiente, sin tener que configurar manualmente cada aplicación.

## 6. **Comprobación del despliegue**
Para comprobar que **_Tomcat_** ha desplegado correctamente nuestra aplicación, podemos consultar el contenido del directorio **webapps**.

Ejecutamos:

```bash
ls -l /var/lib/tomcat10/webapps/
```

<img width="887" height="249" alt="ls y sudo cp" src="https://github.com/user-attachments/assets/2b28ee53-265c-4abb-a6dd-6310d0788a19" />

Si el despliegue se ha realizado correctamente, deberían aparecer los siguientes elementos:

```text
holamundo.war
holamundo/
```

La presencia del **archivo WAR** y del directorio extraído permite comprobar que **_Tomcat_** ha realizado el despliegue de la aplicación.

También podemos comprobar el estado del servicio:

```bash
sudo systemctl status tomcat10
```

<img width="1868" height="622" alt="sudosystemctlstatus" src="https://github.com/user-attachments/assets/e6faff86-bab0-43d6-b9df-67c6233bf102" />

Si aparece como `active (running)`, significa que el servicio **_Tomcat_** está funcionando.

## **7. Acceso a la aplicación desde el navegador**
Una vez comprobado el despliegue, abrimos un navegador web y accedemos a la siguiente dirección:

```text
http://localhost:8080/holamundo/
```

<img width="1919" height="1031" alt="localhost8080" src="https://github.com/user-attachments/assets/133638b8-5708-43b6-a749-56b6d894d5e2" />

## 8. **Conclusión**

Mediante esta práctica se ha aprendido a crear una aplicación web sencilla, empaquetarla en formato **WAR** y desplegarla automáticamente en **_Apache Tomcat_**.

Además, se ha podido comprender el funcionamiento del mecanismo de despliegue automático, mediante el cual **_Tomcat_** detecta los archivos **WAR**, extrae su contenido, configura el contexto de la aplicación y prepara los recursos necesarios para ejecutarla.

Finalmente, se ha comprobado que la aplicación funciona correctamente accediendo a ella desde un navegador web mediante su dirección local.
