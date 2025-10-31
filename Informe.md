# **Base de Datos PostgreSQL y Administración con pgAdmin en Contenedores Docker**

## **1. Título**
**Implementación de contenedores PostgreSQL y pgAdmin mediante Docker**

## **2. Tiempo de duración**
**Tiempo estimado:** 2 horas (120 minutos)

## **3. Fundamentos**

### **¿Qué es PostgreSQL?**
PostgreSQL es un sistema de gestión de bases de datos relacional de código abierto, conocido por su estabilidad, escalabilidad y compatibilidad con estándares SQL. Soporta transacciones ACID, integridad referencial, funciones avanzadas y extensiones personalizadas. Su uso en contenedores Docker permite desplegar entornos de bases de datos de forma flexible y segura, ideal para desarrollo o pruebas.

### **¿Qué es pgAdmin?**
pgAdmin es la herramienta de código abierto más utilizada para gestionar bases de datos PostgreSQL. Está diseñada para simplificar todas las tareas relacionadas con la gestión de base datos (visualización de datos, generar diagramas, crear, actualizar, borrar tablas, etc.) mediante una interfaz gráfica intuitiva.

### **Networking overview**
La red de contenedores se refiere a la capacidad de los contenedores para conectarse y comunicarse entre sí y con servicios de red que no sean de Docker.

Los contenedores tienen la red habilitada de forma predeterminada y pueden realizar operaciones salientes conexiones. Un contenedor no tiene información sobre qué tipo de red es adjuntos a, o si sus pares de red también son contenedores Docker. A El contenedor solo ve una interfaz de red con una dirección IP, una puerta de enlace, una tabla de enrutamiento, servicios DNS y otros detalles de red.

<p align="center">
  <img src="images/figura1.jpg" width="400px">
</p>

## **4. Conocimientos previos**

Para realizar esta práctica, el estudiante necesita tener claros los siguientes temas:

- Conocimientos básicos de **comandos Linux** (cd, ls, cp, nano, etc.)  
- **Manejo del navegador web** para acceder a la interfaz de pgAdmin
- Comprensión básica de **conceptos de redes** en Docker
- Nociones del **bases de datos relacionales (SQL)**  
- Familiaridad con el **entorno Docker** y la terminal

## **5. Objetivos a alcanzar**

- Implementar contenedores Docker para PostgreSQL y pgAdmin.
- Crear una red personalizada en Docker para la - comunicación entre contenedores.
Configurar las credenciales y variables de entorno necesarias.
- Conectar pgAdmin con la base de datos PostgreSQL y crear una base de datos de prueba.

## **6. Equipo necesario**

- Computador con sistema operativo **Windows, Linux o macOS**  
- **Docker Desktop** instalado (versión 24.x o superior)  
- Acceso a **terminal o línea de comandos**  
- Navegador web (Google Chrome, Firefox o Edge)  
- Conexión a internet estable  
- Entorno local configurado de Docker  

## **7. Material de apoyo**

- Documentación oficial de Docker (Networking overview)  
- Documentación oficial de PostgreSQL  
- Documentacion Docker con pgAdmin
- Ejemplos básicos de SQL

## **8. Procedimiento**

### **Paso 1: Crear contenedor de PostgreSQL**

Se ejecuta el contenedor principal de la base de datos PostgreSQL con el siguiente comando:

```bash
docker run -d --name dbpsql -e POSTGRES_PASSWORD=admin -p 5432:5432 postgres
````

**Descripción:**

- **-d**: ejecuta el contenedor en segundo plano.
- **--name dbpsql**: asigna un nombre al contenedor.
- **-e POSTGRES_PASSWORD=admin**: define la contraseña del usuario postgres.
- **-p 5432:5432**: expone el puerto 5432 del contenedor al anfitrión.


<p align="center"> <img src="images/figura2.png" alt="Figura 1-2. Creación del contenedor PostgreSQL" width="800px"> </p>

### **Paso 2: Crear contenedor de pgAdmin**

Se crea el contenedor de administración pgAdmin:

```bash
docker run -d --name pgadmin -p 8090:80 -e PGADMIN_DEFAULT_EMAIL=ebgarcia@sudamericano.edu.ec -e PGADMIN_DEFAULT_PASSWORD=admin dpage/pgadmin4
```

**Descripción:**

- **PGADMIN_DEFAULT_EMAIL**: correo para iniciar sesión en pgAdmin.
- **PGADMIN_DEFAULT_PASSWORD**: contraseña para acceder.
- **-p 8090:80**: asigna el puerto 8090 del anfitrión al puerto 80 del contenedor.

<p align="center"> <img src="images/figura3.png" alt="Figura 1-3. Creación del contenedor pgAdmin" width="800px"> </p>

#### **Accedemos desde el navegador a**

http://localhost:8090

<p align="center"> <img src="images/figura4.png" alt="Figura 1-4. Interfaz de pgAdmin" width="800px"> </p>

### **Paso 3: Crear red personalizada**

Para permitir la comunicación entre contenedores, se crea una red personalizada:

```bash
docker network create --attachable redinterna
```

Se agregan ambos contenedores a la red redsuda

```bash
docker network connect redinterna dbpsql
docker network connect redinterna pgadmin
```

<p align="center"> <img src="images/figura5.png" alt="Figura 1-5. Creación de red redinterna" width="600px"> </p>

Se puede verificar los contenedores conectados a la red

```bash
docker inspect redinterna
```

### **Paso 4: Conexión desde pgAdmin a PostgreSQL**

1. Iniciar sesión en pgAdmin desde el navegador.
2. Seleccionar **Add New Server**.
3. En la pestaña **General**, asignar un nombre (por ejemplo, Servidor-db).
4. En la pestaña **Connection**:

    - Host name/address: dbpsql
    - Port: 5432
    - Username: postgres
    - Password: admin

Guardar los cambios y verificar la conexión.

<p align="center"> <img src="images/figura6.png" alt="Figura 1-6. Configuración de conexión en pgAdmin" width="800px"> </p>

### **Paso 5: Crear una base de datos de prueba**

Dentro de pgAdmin:

1. Hacer clic derecho en el servidor → Create → Database
2. Asignar el nombre de ejemplo app-web
3. Confirmar con Save

<p align="center"> <img src="images/figura7.png" alt="Figura 1-7. Configuración de conexión en pgAdmin" width="800px"> </p>

### **Creación mediante SQL**

También se puede crear una tabla dentro de la base de datos utilizando una sentencia SQL simple.  
Por ejemplo, para crear una tabla llamada `customers` con un identificador y el nombre del cliente:

```sql
CREATE TABLE customers (
	id SERIAL,
	firstname VARCHAR (100)
);
```

## **9. Resultados esperados**

Al finalizar la práctica, el estudiante obtiene:

- Un contenedor PostgreSQL ejecutándose correctamente.
- Un contenedor pgAdmin accesible vía navegador.
- Ambos contenedores comunicados mediante la red redsuda.
- Conexión establecida entre pgAdmin y PostgreSQL.
Una base de datos creada desde la interfaz gráfica.

Esto demuestra el funcionamiento de contenedores interconectados y la utilidad de Docker para implementar entornos de bases de datos aislados y reproducibles.

<p align="center"> <img src="images/figura8.png" alt="Figura 1.8. Creación de la Tabla" width="800px"> </p>

## **10. Bibliografía**

- Docker Inc. (2024). *Networking overview*. Docker Documentation. [https://docs.docker.com/engine/network/](https://docs.docker.com/engine/network/)
- López Cuerva, L. (2023). *pgAdmin para novatos: cómo gestionar bases de datos sin complicaciones*. OpenWebinars. [https://openwebinars.net/blog/pgadmin-para-novatos-como-gestionar-bases-de-datos-sin-complicaciones/](https://openwebinars.net/blog/pgadmin-para-novatos-como-gestionar-bases-de-datos-sin-complicaciones/)
- Amazon Web Services. (2024). *¿Qué es SQL?* AWS. [https://aws.amazon.com/es/what-is/sql/](https://aws.amazon.com/es/what-is/sql/)
- IBM. (2024). ¿Qué es PostgreSQL? https://www.ibm.com/mx-es/topics/postgresql
- Otro Profe Marco. (2024, Abril 27). *Postgresql y pgAdmin con docker*. YouTube. [https://youtu.be/F_aL2Aw5wcE?si=HFE0rrEFvvOofGdA](https://youtu.be/F_aL2Aw5wcE?si=HFE0rrEFvvOofGdA)