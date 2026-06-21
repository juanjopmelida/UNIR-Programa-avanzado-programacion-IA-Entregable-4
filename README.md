# Entregable 4 – Aplicación Flask contenerizada con Docker y despliegue automatizado mediante Azure Pipelines

## 1. Descripción del proyecto

Este proyecto consiste en el desarrollo de una aplicación web sencilla utilizando Flask, su contenerización mediante Docker y la automatización completa del proceso de integración continua y despliegue utilizando Azure Pipelines.

La aplicación responde con un mensaje de saludo cuando se accede a la ruta raíz (`/`).

Además, se han implementado pruebas automatizadas mediante pytest para verificar el correcto funcionamiento de la aplicación antes de generar y desplegar la imagen Docker.

El pipeline realiza automáticamente las siguientes tareas:

1. Descarga del código fuente desde Azure Repos.
2. Ejecución de pruebas unitarias.
3. Construcción de la imagen Docker.
4. Publicación de la imagen en Azure Container Registry (ACR).
5. Despliegue automático en Azure Container Instances (ACI).

---

## 2. Tecnologías utilizadas

* Python 3.12
* Flask 3.0.3
* Pytest 8.2.2
* Docker
* Azure DevOps
* Azure Pipelines
* Azure Container Registry (ACR)
* Azure Container Instances (ACI)

---

## 3. Estructura del proyecto

```text
.
│
├── app
│   ├── __init__.py
│   └── main.py
│
├── tests
│   └── test_app.py
│
├── Dockerfile
├── requirements.txt
├── azure-pipelines.yml
├── .dockerignore
└── README.md
```

### Descripción de los archivos

#### app/main.py

Contiene la aplicación Flask y define la ruta principal de la aplicación.

#### tests/test_app.py

Incluye las pruebas automatizadas desarrolladas con pytest.

#### Dockerfile

Define el proceso de construcción de la imagen Docker.

#### requirements.txt

Contiene las dependencias necesarias para ejecutar la aplicación.

#### azure-pipelines.yml

Define el pipeline de integración continua y despliegue.

---

## 4. Desarrollo de la aplicación Flask

La aplicación ha sido desarrollada utilizando el framework Flask.

Cuando el usuario accede a la ruta raíz (`/`), el servidor devuelve un mensaje de saludo.

Ejemplo:

```text
Hola, esta es una aplicación Flask contenerizada con Docker.
```

---

## 5. Contenerización mediante Docker

La aplicación se distribuye dentro de un contenedor Docker para garantizar su portabilidad y reproducibilidad.

### Características del Dockerfile

* Utiliza una imagen oficial de Python.
* Instala las dependencias definidas en requirements.txt.
* Copia el código fuente al contenedor.
* Expone el puerto 5000.
* Ejecuta automáticamente la aplicación Flask al iniciar el contenedor.

### Construcción de la imagen

```bash
docker build -t flask-entregable4 .
```

### Ejecución local

```bash
docker run -p 5000:5000 flask-entregable4
```

La aplicación quedará disponible en:

```text
http://localhost:5000
```

---

## 6. Pruebas automatizadas

Para garantizar el correcto funcionamiento de la aplicación se ha implementado una prueba unitaria utilizando pytest.

La prueba verifica:

* Que la ruta principal responde correctamente.
* Que el código HTTP devuelto es 200.
* Que el mensaje esperado aparece en la respuesta.

Ejecución manual:

```bash
pytest -q
```

---

## 7. Pipeline de integración continua

El pipeline ha sido implementado mediante Azure Pipelines.

Se ejecuta automáticamente cada vez que se realiza un push a la rama principal.

### Etapa 1: Test

Durante esta etapa:

1. Se instala Python.
2. Se instalan las dependencias.
3. Se ejecutan las pruebas unitarias.

Solo si las pruebas finalizan correctamente el pipeline continúa.

### Etapa 2: Build & Push

Durante esta etapa:

1. Se construye la imagen Docker.
2. Se etiqueta la imagen.
3. Se publica la imagen en Azure Container Registry.

### Etapa 3: Deploy

Durante esta etapa:

1. Se obtiene la imagen publicada en Azure Container Registry.
2. Se crea o actualiza una instancia de Azure Container Instance.
3. Se expone públicamente la aplicación.

---

## 8. Registro de contenedores (ACR)

La imagen generada por el pipeline se almacena en Azure Container Registry.

Repositorio utilizado:

```text
flask-entregable4
```

Las imágenes son etiquetadas automáticamente mediante el identificador de compilación generado por Azure DevOps.

---

## 9. Despliegue en Azure Container Instance

La aplicación se despliega automáticamente en Azure Container Instances.

Características del despliegue:

* Sistema operativo Linux.
* 1 vCPU.
* 1,5 GB de memoria.
* Exposición pública mediante DNS.

Una vez finalizado el despliegue, Azure proporciona una URL pública desde la cual se puede acceder a la aplicación.

---

## 10. Evidencias

### Evidencia 1 – Pipeline completo

[Insertar captura del pipeline completado correctamente]

### Evidencia 2 – Ejecución de pruebas

[Insertar captura de pytest ejecutándose correctamente]

### Evidencia 3 – Construcción de la imagen Docker

[Insertar captura de la etapa Build & Push]

### Evidencia 4 – Imagen publicada en ACR

[Insertar captura del repositorio en Azure Container Registry]

### Evidencia 5 – Despliegue en Azure Container Instances

[Insertar captura de la etapa Deploy]

### Evidencia 6 – Aplicación en funcionamiento

[Insertar captura del navegador mostrando la aplicación]

---

## 11. Conclusiones

Mediante este proyecto se ha desarrollado una aplicación Flask contenerizada con Docker y desplegada automáticamente utilizando Azure Pipelines.

La integración continua permite automatizar completamente el proceso de validación, construcción, publicación y despliegue, reduciendo errores manuales y garantizando que únicamente se desplieguen versiones verificadas mediante pruebas automatizadas.

La utilización de contenedores facilita además la portabilidad de la aplicación y asegura un comportamiento consistente entre distintos entornos de ejecución.
