# Informe de Práctica: Contenerización de una Aplicación Frontend
## 1. Titulo

Construcción y empaquetamiento de una aplicación web construida en React mediante un Dockerfile logrando su despliegue aislado y optimizado en el puerto 8000.

## 2. Tiempo de duración

15 minutos 

## 3. Fundamentos:

El desarrollo moderno requiere herramientas que permitan levantar entornos de trabajo de forma rápida, estandarizada y sin afectar el sistema operativo base. En esta práctica, el pilar central es el Dockerfile, un archivo de configuración que actúa como una receta de código. Mediante este archivo de texto plano, es posible estructurar de forma secuencial toda la infraestructura necesaria para compilar, empaquetar y aislar la aplicación, declarando los pasos de instalación en lugar de configurar el entorno de dependencias manualmente en la máquina host.

Para que una aplicación frontend basada en React y Vite funcione eficientemente en producción, es vital entender el proceso de compilación. En su estado de desarrollo, el código fuente depende de un servidor local pesado y módulos de Node extensos. Al usar comandos como `npm run build`, Vite compila y optimiza todo el código TypeScript y los componentes visuales, transformándolos en archivos web estáticos puros dentro de una carpeta llamada `dist`. Esto permite que la aplicación final sea extremadamente ligera y no requiera de todo el entorno de desarrollo para ser ejecutada.

![Estructura de archivos de un proyecto React mostrando la carpeta dist generada tras compilar con Vite](img/vite.jpg)

Otro concepto crítico aplicado es el Ciclo de Vida y la Efimeridad de las Imágenes Docker. Al construir la imagen a partir del Dockerfile, cada comando genera una capa de solo lectura. Si el entorno se detiene o se recrea, la estructura de la aplicación permanece intacta dentro del paquete de la imagen. Al ejecutar el comando de previsualización de Vite dentro del contenedor, el sistema levanta un servidor de producción nativo diseñado específicamente para servir los archivos compilados de la carpeta `dist`, garantizando que el entorno web sobreviva idéntico a cualquier reinicio del ciclo de vida del contenedor.

Finalmente, el acceso a la aplicación se apoya en el uso de Redes y Mapeo de Puertos. Por diseño, los contenedores de Docker corren en un aislamiento de red total respecto al sistema operativo de nuestra computadora. Al declarar explícitamente el mapeo de puertos mediante la bandera `-p 8000:8000`, estamos creando un puente de comunicación directo desde el puerto físico de nuestra computadora host hacia el puerto interno donde el contenedor está sirviendo la aplicación. Esto nos permite abrir cualquier navegador, ingresar a la dirección local y cargar la interfaz gráfica de la aplicación web en tiempo real.

![Diferencia entre el aislamiento de red interno del contenedor Docker y el mapeo de puertos hacia la computadora host](img/ports.webp)

## 4. Conocimientos previos.
   
Para realizar esta práctica el estudiante necesitó:

- Comprensión de la arquitectura básica de contenedores y la automatización de despliegues mediante archivos de configuración.

- Entendimiento de la sintaxis, directivas y estructuración de instrucciones dentro de un Dockerfile.

- Conceptos de compilación de código fuente (React/Vite) y la generación de recursos estáticos optimizados para producción.

- Manejo de redes en contenedores, exposición y mapeo de puertos físicos hacia entornos aislados.

## 5. Objetivos a alcanzar
   
- Crear un archivo Dockerfile adecuado y bien estructurado en la raíz del proyecto para automatizar el empaquetamiento de la aplicación.

- Implementar el comando de construcción de imágenes para compilar el código TypeScript y empaquetar el frontend con sus dependencias instaladas.

- Desplegar un contenedor funcional a partir de la imagen generada, aplicando un mapeo de puertos específico hacia el puerto 8000 de la máquina host.

- Validar el correcto funcionamiento de la interfaz web en el navegador y su aislamiento al intentar comunicarse con una API externa.

## 6. Equipo necesario:
  
- Computador con Windows / Docker Desktop (WSL2).

- Entorno de desarrollo de Node.js y gestor de paquetes npm instalados localmente.

- Visual Studio Code.

- Terminal de comandos (CMD o PowerShell).

## 7. Material de apoyo.
   
- Documentación oficial de Docker: Dockerfile reference y mejores prácticas para la construcción de imágenes.

- Documentación de Vite: Guía de despliegue en producción y configuración del comando CLI preview.

- Repositorio del proyecto Frontend: Código fuente de la aplicación React.
  
## 8. Procedimiento

Paso 1: Preparación del entorno y clonación
Se abrió la terminal y se ejecutó el comando de Git para clonar el repositorio del frontend de manera local. Posteriormente se accedió a la carpeta raíz del proyecto y se instalaron todas las dependencias necesarias mediante el comando de Node.

Comandos Utilizados
- git clone https://github.com/Daviddotcoms/suda-frontend-s6.git
- cd suda-frontend-s6
- npm install

Paso 2: Creación del archivo de configuración Dockerfile
Se creó un archivo plano llamado exactamente `Dockerfile` en la raíz de la aplicación para automatizar el empaquetamiento. Dentro de este, se configuraron las instrucciones secuenciales para que Node compile la aplicación de React basada en Vite, generando los recursos estáticos listos dentro de la carpeta `dist`.

Código Principal Utilizado (Dockerfile)
- FROM node:18-alpine AS build
- WORKDIR /app
- COPY package*.json ./
- RUN npm install
- COPY . .
- RUN npm run build
- FROM node:18-alpine
- RUN npm install -g static-server
- COPY --from=build /app/dist ./dist
- EXPOSE 8000
- CMD ["static-server", "-p", "8000", "dist"]

Paso 3: Construcción de la imagen Docker
Con el motor de Docker Desktop activo se procedió a compilar la receta del Dockerfile utilizando la consola. Este comando procesó secuencialmente cada una de las capas de instalación e instrucciones hasta empaquetar de forma aislada la imagen de producción de nuestro frontend.

Comandos Utilizados
- docker build -t suda-frontend-app .

Paso 4: Ejecución del contenedor y verificación en red
Se levantó el contenedor a partir de la imagen generada, aplicando una bandera para independizar la terminal y mapeando directamente el puerto 8000 de la máquina host. Finalmente, se abrió el navegador web en la dirección local para validar el despliegue correcto y aislado de la interfaz gráfica de la aplicación.

Comandos Utilizados
- docker run -d -p 8000:8000 --name contenedor-suda suda-frontend-app

Figura 1-1. Diagrama de la práctica.

<div align="center">
  <img src="img/diagrama.svg" alt="Figura 1-1" width="800"/>
  <p><b>Figura 1-1. Diagrama de la práctica.</b></p>
</div>

## 9. Resultados esperados:
    
Los resultados obtenidos al finalizar la práctica son los siguientes:

- **Empaqueta y Aislamiento de la Aplicación:** Se logró automatizar la construcción de la imagen de producción para el frontend utilizando un Dockerfile optimizado. El entorno compila correctamente el código TypeScript eliminando los módulos de desarrollo y aislando los recursos estáticos listos de la aplicación de React dentro del contenedor de manera segura y autónoma.

![Construcción exitosa de las capas de la imagen en la terminal de comandos](img/evidencia1.png)

- **Despliegue y Previsualización Eficiente:** Se validó que el contenedor ejecute el servidor de producción nativo de Vite en segundo plano. Al activarse el servicio, se procesan los archivos optimizados de la carpeta `dist` lo que garantiza que la aplicación web se mantenga activa y con un consumo de recursos mínimo independientemente de los cambios del sistema local.

![Contenedor de Docker activo en segundo plano mostrando su ID de ejecución](img/evidencia2.png)

- **Mapeo de Puertos y Acceso en Red Local:** Se comprobó la comunicación directa entre la red aislada de Docker y la máquina física mediante la asignación del puerto 8000. Al ingresar desde el navegador web host la interfaz gráfica de la aplicación React carga de inmediato confirmando que el redireccionamiento de puertos externos funciona de manera correcta y estable.

![Interfaz de la aplicación React cargando correctamente en localhost puerto 8000](img/evidencia3.png)

## 10. Bibliografía
    
- Docker Inc. (2026). *Referencia del Dockerfile* [Documentación oficial]. Docker Docs. https://docs.docker.com/engine/reference/builder/

- Docker Inc. (2026). *Conceptos de redes en Docker y mapeo de puertos* [Documentación oficial]. Docker Docs. https://docs.docker.com/network/

- Node.js Foundation. (2026). *Imagen oficial de Node.js en Docker Hub* [Repositorio de software]. Docker Hub. https://hub.docker.com/_/node

- Vite Dev. (2026). *Guía de despliegue y comando de previsualización en producción (Vite Preview)* [Documentación oficial]. Vite. https://vitejs.dev/guide/static-deploy.html