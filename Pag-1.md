# Clase 1 16/01/2025
Dr Tuxtter
***
## Fork Bomb
> :(){ :|:& };:

Se trata de un comando en Bash que consume en un instante todos los recursos de una PC gracias a que se llama recursivamente.
***
## Diagrama de flujo de implementación de servidor Web
LB -> Web -> ARI -> MySQL Cluster DB Percona DB
***
## Algunas herramientas a utilizar
* Docker Desktop
* Terraform
* Debian Config
***
## Infraestructura como código
Esta técnica permite , por ejemplo, levantar 100 servidores en un instante mediante líneas de código

AWS implementa técnicas de cómputo en la nube similares, pero para hacrlo nosotros mismos usaremos Docker y Terraform.

Vagrant es una alternativa, pero solo si se usan *boxes* (plantillas) oficiales.

**Los siguientes pasos son**:
* Construir la imagen usando Debian y un dockerfile
* Crea la imagen
* Subir la imagen a DockerHub
* Usar la imagen en el código

**Checar github galera dockerfile como ejemplo**
***