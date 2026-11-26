# Practica 8 - Ansible y Docker

**Estudiante:** Victor Enriquez Nuñez Carvajal  
**Matrícula:** 2012-0048  
**Asignatura:** Electiva 2  

---

Esta práctica levanta cinco contenedores Ubuntu con SSH y usa Ansible para configurarlos. Las conexiones se hacen a `127.0.0.1` mediante los puertos `2221` a `2225`, publicados por Docker Compose; los nombres `servidor1` a `servidor5` identifican los hosts en el inventario.

## Requisitos

- Docker con Docker Compose.
- Ansible instalado en el entorno que ejecutará los comandos (WSL Ubuntu si usas Windows).
- `sshpass` en el entorno de Ansible para autenticar por contraseña:

  ```bash
  sudo apt update
  sudo apt install -y ansible sshpass
  ```

En Windows puedes instalar WSL desde PowerShell con `wsl --install` y luego ejecutar los comandos siguientes dentro de la distribución Ubuntu. Activa también la integración de Docker Desktop con esa distribución WSL.

## Levantar los servidores

Desde la carpeta del proyecto:

```bash
docker compose up -d --build
docker compose ps
```

La imagen instala OpenSSH Server, Python 3 y sudo. En cada contenedor se crea el usuario `ansible` con la contraseña `ansible` y sudo sin contraseña.

## Probar la conexión y ejecutar el playbook

```bash
ansible servidores -m ping
ansible-playbook playbook.yml
```

El playbook actualiza la caché de APT, crea el usuario `itla`, crea `/home/itla/app/hola.txt` con la identificación del estudiante e instala `cowsay` y `htop` en los cinco servidores. Puedes comprobar el resultado con:

```bash
ansible servidores -a "cat /home/itla/app/hola.txt"
```

## App web para Render

El directorio `web/` contiene una app HTTP mínima para usar Render Web Service. Es independiente del Dockerfile de la raíz, que continúa siendo la imagen SSH usada por los cinco servidores Ansible. La app escucha en el puerto indicado por la variable `PORT` que Render configura automáticamente.

Para probar la app localmente:

```bash
docker build -t practica-8-web -f web/Dockerfile web
docker run --rm -p 8080:8080 -e PORT=8080 practica-8-web
```

Abre `http://localhost:8080` en el navegador. El endpoint de comprobación es `http://localhost:8080/healthz`.

## Publicar la app y desplegar en Render

El workflow `.github/workflows/deploy.yml` se ejecuta al hacer `push` a `main`. Construye **`web/Dockerfile`** para `linux/amd64`, publica la imagen en Docker Hub con las etiquetas `web-latest`, `web-<SHA>` y `web-<fecha-UTC>`, y solicita a Render desplegar la imagen etiquetada con el SHA.

### Configuración de GitHub Secrets:
En **Settings > Secrets and variables > Actions**:
- `DOCKERHUB_USERNAME`: Usuario de Docker Hub.
- `DOCKERHUB_TOKEN`: Access Token de Docker Hub.
- `RENDER_API_KEY`: API Key de Render.
- `RENDER_SERVICE_ID`: Service ID del Web Service en Render.

## Detener los contenedores

```bash
docker compose down
```
