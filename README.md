# Taller Jenkins App

Aplicación de ejemplo para practicar integración y entrega continua con Jenkins. Está escrita en Java 21, usa Maven para compilar y probar, y expone una API HTTP mínima sin dependencias de framework.

## Requisitos

- JDK 21
- Maven 3.9 o superior
- Docker (opcional, para ejecutar la imagen)

## Ejecutar localmente

Ejecuta las pruebas y empaqueta el proyecto:

```bash
mvn test
mvn package
```

Inicia la aplicación:

```bash
java -jar target/taller-app.jar
```

Por defecto escucha en el puerto `8000`. Puedes cambiarlo mediante la variable de entorno `PORT`:

```bash
PORT=8080 java -jar target/taller-app.jar
```

## API

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/health` | Comprueba que el servicio está disponible. |
| `GET` | `/version` | Devuelve la versión de la aplicación. |
| `GET` | `/sumar?a=2&b=3` | Suma dos números enteros. |

Ejemplos:

```bash
curl http://localhost:8000/health
curl http://localhost:8000/version
curl 'http://localhost:8000/sumar?a=2&b=3'
```

Las rutas responden JSON. `/sumar` devuelve el resultado cuando los parámetros son enteros y un error HTTP `400` cuando faltan o no son válidos.

## Docker

Construye y ejecuta la imagen:

```bash
docker build -t taller-app .
docker run --rm -p 8000:8000 taller-app
```

La aplicación quedará disponible en `http://localhost:8000`.

## Pipeline de Jenkins

El `Jenkinsfile` define un pipeline que:

1. Ejecuta las pruebas Maven y publica sus resultados.
2. Construye la imagen Docker.
3. Ejecuta una comprobación de `/health`.
4. Despliega la nueva imagen en el puerto `8000` y verifica `/version`.

El despliegue requiere que el agente de Jenkins pueda ejecutar Docker y acceder a la aplicación mediante el host `docker`, tal como está configurado en el `Jenkinsfile`. Si una etapa falla, el pipeline se marca como fallido.
