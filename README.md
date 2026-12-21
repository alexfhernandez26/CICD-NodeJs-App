# CI/CD Node.js App

Proyecto práctico de DevOps para automatizar la construcción, validación, publicación y despliegue de una aplicación Node.js mediante Docker y GitHub Actions. El entorno de producción es un servidor Ubuntu ejecutado localmente en VMware.

La aplicación utiliza Express para servir una interfaz web de contenido de vídeo y escucha en el puerto `3000`.

## Tecnologías utilizadas

| Tecnología | Uso en el proyecto |
| --- | --- |
| Node.js 22 y Express | Entorno de ejecución y servidor web |
| Git y GitHub | Control de versiones y repositorio de código fuente |
| Docker | Construcción de imágenes y ejecución de contenedores |
| Docker Compose | Configuración y ejecución local de la aplicación |
| Docker Hub | Registro de imágenes Docker |
| GitHub Actions | Automatización del pipeline CI/CD |
| GitHub Actions Self-hosted Runner | Ejecución del despliegue en producción |
| WSL (Ubuntu) | Entorno de desarrollo |
| VMware y Ubuntu 24.04 LTS | Infraestructura de producción local |

## Arquitectura y flujo CI/CD

```mermaid
flowchart TD
    A[Desarrollo en WSL] -->|git push a main| B[GitHub Actions]
    B --> C[CI - GitHub-hosted runner]
    C --> D[Construir imagen Docker]
    D --> E[Validar aplicación con curl]
    E --> F[Publicar imagen en Docker Hub]
    F --> G[CD - Self-hosted runner]
    G --> H[Descargar imagen y reemplazar contenedor]
    H --> I[Validar aplicación en prod-server]
```

El pipeline se activa automáticamente con cada `push` a la rama `main`. La integración continua (CI) se ejecuta en un runner administrado por GitHub. El despliegue continuo (CD) se ejecuta en el runner instalado en el servidor local y comienza cuando la CI termina correctamente.

### Entorno de producción

| Componente | Configuración |
| --- | --- |
| Servidor | `prod-server` |
| Virtualización | VMware |
| Sistema operativo | Ubuntu 24.04 LTS |
| IP privada | `192.168.226.128` |
| Red | NAT |
| Recursos | 4 vCPU, 8 GB de RAM, 40 GB de disco |
| Puerto de la aplicación | `3000` |
| Runner | `self-hosted`, `linux`, `x64`, `production` |

El runner se conecta a GitHub desde la red local y ejecuta los comandos de Docker directamente en producción. La IP privada solo es accesible desde la red correspondiente.

## Estructura del proyecto

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml
├── public/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── compose.yaml
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

## Ejecutar la aplicación localmente

### Con Node.js

Requiere Node.js y npm.

```bash
npm ci
npm start
```

### Con Docker Compose

Requiere Docker y Docker Compose.

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f
```

Acceder a <http://localhost:3000>. Para detener y eliminar los contenedores creados por Compose, ejecutar `docker compose down`.

### Dockerfile y Docker Compose

El `Dockerfile` utiliza `node:22-alpine`, instala las dependencias con `npm ci`, copia el código fuente y ejecuta `npm start`. Se copian primero los archivos de dependencias para aprovechar la caché de construcción. `.dockerignore` excluye dependencias locales, archivos de Git y archivos de entorno.

El archivo `compose.yaml` define el servicio `app`, la imagen `video-content-app:1.0`, el contenedor `video-app`, la publicación del puerto `3000:3000` y la política de reinicio `unless-stopped`.

## Configuración de Docker Hub y GitHub

1. Crear el repositorio `video-content-app` en Docker Hub.
2. Generar un Personal Access Token (PAT) de Docker Hub con permisos de lectura y escritura para autenticar el pipeline y publicar imágenes.
3. En el repositorio de GitHub, acceder a **Settings → Secrets and variables → Actions → New repository secret** y registrar los siguientes secretos.

| Secret | Descripción |
| --- | --- |
| `DOCKERHUB_USERNAME` | Nombre de usuario de Docker Hub |
| `DOCKERHUB_TOKEN` | Token de acceso generado en Docker Hub |

El workflow obtiene estos valores mediante `${{ secrets.DOCKERHUB_USERNAME }}` y `${{ secrets.DOCKERHUB_TOKEN }}`. El token se entrega a `docker login` a través de `--password-stdin` y permite ejecutar `docker push`.

## Pipeline de integración continua (CI)

El trabajo `build-and-push` del archivo [`.github/workflows/ci.yml`](.github/workflows/ci.yml) utiliza `ubuntu-latest`, un runner administrado por GitHub.

1. **Checkout code** — descarga el código fuente del repositorio.
2. **Build Docker image** — construye una imagen a partir del Dockerfile.
3. **Test application** — inicia un contenedor temporal y valida la respuesta HTTP mediante `curl`, utilizando reintentos para dar tiempo al arranque de Node.js.
4. **Login to Docker Hub** — autentica el runner con los secretos de GitHub.
5. **Push Docker image** — publica la imagen validada en Docker Hub.

La variable `IMAGE_NAME` contiene `<usuario>/video-content-app`. La variable `$GITHUB_SHA`, proporcionada por GitHub Actions, contiene el identificador del commit y se utiliza como etiqueta de la imagen. Así, CI y CD trabajan con la misma versión.

## Configuración del self-hosted runner

En GitHub, acceder a **Settings → Actions → Runners → New self-hosted runner** y seleccionar Linux y x64. Ejecutar en el servidor las instrucciones de descarga y configuración proporcionadas por GitHub.

```bash
ssh alex@192.168.226.128
```

Asignar al runner el nombre `prod-server` y la etiqueta personalizada `production`. El usuario que ejecuta el runner debe tener acceso a Docker. Desde el directorio de instalación `actions-runner`, instalarlo como servicio:

```bash
sudo ./svc.sh install alex
sudo ./svc.sh start
sudo ./svc.sh status
```

El runner queda disponible para ejecutar trabajos incluso tras reiniciar el servidor. Comprobar su estado **Idle** en GitHub antes del despliegue.

## Pipeline de despliegue continuo (CD)

El trabajo `deploy` utiliza estas instrucciones para depender del resultado de la CI y seleccionar el servidor local.

```yaml
needs: build-and-push
runs-on: [self-hosted, linux, x64, production]
```

| Etiqueta | Significado |
| --- | --- |
| `self-hosted` | Runner administrado por nosotros |
| `linux` | Sistema operativo Linux |
| `x64` | Arquitectura x86-64 |
| `production` | Etiqueta personalizada del entorno de producción |

El trabajo ejecuta los siguientes pasos en el servidor.

1. **Pull Docker image** — descarga la imagen asociada al commit desde Docker Hub.
2. **Remove previous container** — elimina el contenedor `video-app` si existe.
3. **Deploy application** — inicia la nueva versión con el puerto `3000` publicado y reinicio automático `unless-stopped`.
4. **Verify deployment** — comprueba mediante HTTP que la aplicación responde en producción.

El reemplazo del contenedor puede provocar una interrupción breve del servicio. La configuración `concurrency` evita ejecutar simultáneamente varios pipelines de producción.

## Activar y verificar el pipeline

Para desplegar un cambio, subirlo a `main`:

```bash
git add .
git commit -m "Update application"
git push origin main
```

Verificar el resultado en la pestaña **Actions** de GitHub y en el repositorio de Docker Hub. En producción, comprobar el contenedor y sus logs:

```bash
ssh alex@192.168.226.128
docker ps
docker logs video-app
```

Aplicación desplegada en <http://192.168.226.128:3000>, accesible desde la red local.

## Referencias

- [Proyecto original de Amitabh-DevOps](https://github.com/Amitabh-DevOps/CICD-NodeJs-App)
- [Vídeo del curso](https://www.youtube.com/watch?v=EECHnbOIVZQ)

Proyecto adaptado como práctica de Docker y CI/CD con un entorno de producción local.
