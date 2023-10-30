---

## Guía de Instalación de Troopers Stay - Sistema de Gestión de Alojamientos

### Requisitos Previos
- [MySQL](https://dev.mysql.com/downloads/mysql/) y [MySQL Workbench 8.0](https://dev.mysql.com/downloads/workbench/)
- [Java JDK](https://www.oracle.com/java/technologies/javase-jdk18-downloads.html) versión 18

### Pasos de Instalación

1. **Clonar el Repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/troopers-stay.git
   cd troopers-stay
   ```

2. **Configurar la Base de Datos:**
   - Editar el archivo `database.properties-example` en la carpeta `BASE DE DATOS JTT`.
   - Renombrar el archivo a `database.properties` y reemplazar las credenciales:
     ```properties
     DB_URL=jdbc:mysql://localhost:3306/trooper_stay
     DB_USERNAME=tu_usuario_mysql
     DB_PASSWORD=tu_contraseña
     ```
   
3. **Inicializar la Base de Datos:**
   - Ejecutar el script `trooper_stay.sql` que se encuentra en la carpeta `BASE DE DATOS JTT` en MySQL Workbench.

4. **Compilar y Ejecutar el Programa:**
   - Compilar el código fuente Java.
     ```bash
     javac -classpath .:./lib/* TroopersStayMain.java
     ```
   - Ejecutar el programa.
     ```bash
     java -classpath .:./lib/* TroopersStayMain
     ```

5. **Acceder al Sistema:**
   - Abre tu navegador web y accede a `http://localhost:puerto-del-servidor` para utilizar Troopers Stay.

### Problemas Comunes y Soluciones
- **Problema:** No se puede conectar a la base de datos.
  - **Solución:** Asegúrate de que las credenciales en `database.properties` sean correctas y de que MySQL esté en ejecución.

- **Problema:** Error durante la ejecución del script SQL.
  - **Solución:** Verifica el script `trooper_stay.sql` para asegurarte de que no haya errores de sintaxis y de que esté apuntando a la base de datos correcta.

---
