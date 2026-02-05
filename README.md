# Práctica Evaluable: Automatización de Datos en Odoo con Python

## Descripción
Esta práctica consiste en el desarrollo de un proceso ETL (Extracción, Transformación y Carga) mediante Python para importar datos desde un archivo CSV a una base de datos PostgreSQL utilizada por Odoo, ejecutándose en contenedores Docker.

El objetivo es automatizar la carga de un listado de centros educativos en una tabla de la base de datos, cumpliendo los requisitos técnicos establecidos.

## Tecnologías Utilizadas
- Python 3.10 o superior
- Docker Desktop
- Odoo (contenedor Docker)
- PostgreSQL (contenedor Docker)
- pgAdmin
- Librerías Python:
  - pandas
  - psycopg2-binary

## Estructura del Proyecto
yaml/
docker-compose.yaml
importar.py
prueba.py
listado.csv
README.md
captura.png

## Procedimiento

### 1. Configuración del entorno
En primer lugar se levantan los contenedores de Odoo, PostgreSQL y pgAdmin mediante Docker Compose utilizando el comando docker compose up -d.
Posteriormente se comprueba que los contenedores están en ejecución mediante docker ps.

### 2. Preparación del entorno Python
Se crea y activa un entorno virtual de Python.
A continuación se instalan las dependencias necesarias para la práctica, concretamente las librerías pandas y psycopg2-binary.

### 3. Comprobación de conexión a la base de datos
Se ejecuta el script prueba.py para verificar que la conexión con la base de datos PostgreSQL es correcta.
Si la conexión se establece correctamente, el script muestra un mensaje de confirmación por terminal.

### 4. Ejecución del proceso ETL
El script importar.py realiza las siguientes tareas:
- Lectura del archivo CSV con codificación latin1.
- Creación automática de la tabla import_centros si no existe, utilizando campos de tipo TEXT.
- Inserción de los datos recorriendo el DataFrame mediante iloc.
- Confirmación de la transacción únicamente si no se producen errores durante la inserción.

Una vez ejecutado el script, se muestra un mensaje indicando el número de registros insertados correctamente.

### 5. Verificación de los datos
Desde pgAdmin se ejecuta una consulta SELECT sobre la tabla import_centros para comprobar que los datos han sido cargados correctamente en la base de datos.

## Evidencias
En el archivo captura.png se puede observar:
- La terminal de VS Code mostrando el mensaje de ejecución correcta del script.
- pgAdmin mostrando el resultado de la consulta SELECT sobre la tabla creada.
- La barra de tareas y el reloj del sistema visibles, verificando que la práctica se ha realizado desde el equipo del alumno.

## Autor
Práctica realizada por Gonzalo Durán y Alfonso Iván Barrios.
