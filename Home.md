# Wiki de Parte 2: Proyecto de Redes

En este proyecto se hizo uso de python, para crear la página web, con ayuda de Flask.
Se utilizo docker para la contenerización de la aplicación.
Se hizo uso de Kubernetes en Azure, para poder consumir la aplicación.
Se utilizo Jenkins para poder aplicar el CI/CD.
## Jenkins:
Jenkins se encarga de hacer la imagen de Docker y subirla a DockerHub, para así luego poder conectarse al k8s alojado en Azure, y poder realizar el despliegue de la aplicación con los cambios realizados.
Jenkins se ejecuta una vez se haya realizado un Push en el repositorio.

