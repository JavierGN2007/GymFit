# GymFit - Gestión de Socios

## Funcionalidades principales
* **Formulario de alta de socios:** Recogida de datos personales, modalidad de cuota, actividad seleccionada y cuenta bancaria
* **Validación de datos:** Comprobación de datos obligatorios y verificación de formato
* **Alertas visuales:** Ventana emergente de error personalizada
* **Limpieza rápida:** Botón **Limpiar** que reestablece todos los campos

## Tecnologías utilizadas
* **Lenguaje:** Java 21
* **Interfaz gráfica:** JavaFX 21 + FXML
* **Diseño visual:** Scene Builder
* **Gestión de dependencias:** Maven
* **Entorno de desarrollo:** IntelliJ IDEA

## Distribución e instalación

### Windows (JAR firmado, ejecutable `.exe` e instalador)

1. **Firma del JAR:** se firma el archivo `GymFit.jar` con `jarsigner` utilizando el almacén de claves (`gymfit_keystore.jks`) para generar `GymFit-firmado.jar` (el almacén de claves y los scripts con datos sensibles quedan excluidos del control de versiones mediante `.gitignore`).
2. **Ejecutable de Windows:** mediante **Launch4j** (`gymfit_launch4j.xml`), se genera el ejecutable `GymFit.exe` (junto con su icono `GymFitIcon.ico`) a partir de la aplicación empaquetada.
3. **Instalador de Windows:** mediante **Inno Setup Compiler** (`GymFit_Setup.iss` y `licencia.txt`), se compila el instalador `GymFit_setup.exe` para instalar la aplicación en Windows.

### Paquete Linux (`.deb`)

Como el desarrollo se realiza en Windows, no se ha generado el `.deb` en este equipo. En un sistema basado en Debian o Ubuntu, el paquete `.deb` se generaría utilizando **`checkinstall`** sobre el comando o script de instalación del proyecto (por ejemplo, ejecutando `sudo checkinstall -D --install=no` para crear el paquete `.deb` sin instalarlo en esa máquina y completando los datos del paquete cuando lo solicite).

| Acción | Comando | Descripción |
| :--- | :--- | :--- |
| Instalar | `sudo dpkg -i paquete.deb` | Instala el paquete `.deb` en el sistema. |
| Desinstalar | `sudo apt-get remove paquete` | Elimina el paquete manteniendo los archivos de configuración. |
| Limpiar | `sudo apt-get clean` | Limpia la caché de paquetes descargados por APT. |
| Purgar | `sudo apt-get purge paquete` | Elimina el paquete y también sus archivos de configuración. |

## Distribución y prueba

* **Enlace de descarga del instalador:** [Descargar GymFit_setup.exe (Release v1.0.0)](https://github.com/JavierGN2007/GymFit/releases)

### Aplicación encontrada en el buscador de Windows
![GymFit Manager en buscador](capturas/buscador.png)

### Ejecución de la aplicación tras la instalación
![GymFit Manager arrancado](capturas/arranque.png)

### Desinstalación de la aplicación
![Desinstalación de GymFit Manager](capturas/eliminado.png)
