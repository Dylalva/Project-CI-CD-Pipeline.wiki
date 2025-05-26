# 📋 Requisitos:

Antes de empezar, asegúrate de tener:

1. **Azure Subscription** activa.
2. Una **VM en Azure** con Jenkins instalado y accesible.
3. **Cuenta en Docker Hub** (o ACR) y credenciales disponibles.
4. **Cluster AKS** creado, con `kubectl` configurado en **Azure**.

# Instalación de **Jenkins**

Para este proyecto vamos a utilizar Jenkins desde una imagen de docker, por lo que necesitamos instalarlo en la máquina virtual.
## 1. Descargar Docker en la VM

```Bash
apt-get update
apt-get install -y docker.io
```

## 2. Descargar la imagen de Jenkins
```bash
docker pull jenkins/jenkins
```

### 3. Ejecución del contenedor con la imagen de Jenkins
```Bash
docker run -d \
  --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

### 4. Verificar si esta corriendo el contenedor:

```Bash
docker ps
```
---

# Configuración de **Jenkins**