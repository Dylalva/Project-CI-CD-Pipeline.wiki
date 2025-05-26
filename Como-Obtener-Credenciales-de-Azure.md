# Como Obtener Credenciales de Azure

## Creación de credenciales Azure para Jenkins

1. **Ingresar al portal de Azure Active Directory**

   * Accede al portal de Azure y entra a la sección **Azure Active Directory**.

2. **Registrar una nueva aplicación**

   * En la pestaña **Overview**, haz clic en **Add > App registration**.
   * Completa el nombre de la aplicación (ejemplo: `CI-CD-K8S`).
   * Selecciona el tipo de cuentas soportadas (generalmente "Accounts in this organizational directory only").
   * Opcionalmente agrega un Redirect URI si es necesario.
   * Haz clic en **Register** para crear la aplicación.

3. **Obtener IDs esenciales**

   * Copia el **Application (client) ID** y el **Directory (tenant) ID** que aparecen en el resumen de la aplicación registrada.

4. **Crear un secreto de cliente**

   * Ve a la sección **Certificates & secrets**.
   * Crea un nuevo **Client Secret** y guarda el valor generado (será necesario para Jenkins).

---

Y listo, con eso tienes las credenciales necesarias para que Jenkins.
