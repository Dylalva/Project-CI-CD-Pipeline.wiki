# Pasos para la creación de una VM en **Azure**

---

## 📋 Requisitos:

Antes de empezar, asegúrate de tener:

1. **Azure Subscription** activa.

---

## Crear Máquina Virtual

### 1. Accede al portal de Azure

* Ingresa a [https://portal.azure.com/](https://portal.azure.com)
* Dirígete a **Create a resource** > **Virtual Machine**

### 2. Configura los detalles básicos de la VM

* **Subscription:** Selecciona tu suscripción (ejemplo: *Azure for Students*).
* **Resource group:**

  * Selecciona un grupo existente o crea uno nuevo, por ejemplo: `VM-JENKINS`.
* **Virtual machine name:** Pon un nombre claro, por ejemplo: `VM-Jenkins`.
* **Region:** Elige la región donde se desplegará la VM, ej. `(US) West US 2`.
* **Availability options:**

  * Selecciona `Availability zone`.
* **Zone options:**

  * Selecciona `Self-selected zone`.
* **Availability zone:**

  * Elige `Zone 1` (puedes seleccionar varias zonas si quieres).

### 3. Selecciona la imagen del sistema operativo y tamaño

* **Security type:** Elige `Standard`.
* **Image:** Selecciona `Ubuntu Server 24.04 LTS - x64 Gen2` (o alguna otra versión de **Ubuntu**).
* **VM architecture:** Selecciona `x64`.
* **Size:** Escoge un tamaño acorde a tus necesidades, por ejemplo `Standard_B2s` (2 vCPUs, 4 GiB RAM).

### 4. Configura la cuenta de administrador

* **Authentication type:** Selecciona `SSH public key`.
* **Username:** Pon un nombre de usuario, por ejemplo: `azureuser`.
* **SSH public key source:** Selecciona `Generate new key pair`.
* **Key pair name:** Pon un nombre para la llave SSH, por ejemplo: `VM-Jenkins_key`.

### 5. Configurar reglas de puerto de entrada

* **Public inbound ports:** Selecciona `Allow selected ports`.
* **Select inbound ports:** Escoge `SSH (22)` para permitir acceso remoto vía SSH.

### 6. Revisar y Crear la VM

Una vez completados los pasos anteriores creamos la máquina virtual.
> Si se desea se pueden hacer más configuraciones.

## Anexos.

![Configuración Inicial](https://github.com/user-attachments/assets/d431ab78-34cf-4650-95e9-99111aaa1529)
![Imagen de SO](https://github.com/user-attachments/assets/d4c00f96-dfaf-49f9-b26b-26b9deaaf583)
![Seguridad](https://github.com/user-attachments/assets/f48f674d-327c-40fd-a7c1-603ac53a55c2)
![Revisión y Creación](https://github.com/user-attachments/assets/625d415b-cc38-474c-b9d4-6e42721dfa8a)



