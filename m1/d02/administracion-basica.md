# S02 – Primeras tareas de administración y repositorio del curso

## 1. Objetivo de la práctica

El objetivo de esta práctica es adquirir conocimientos básicos de administración de sistemas Linux, gestionar usuarios y grupos, configurar permisos de acceso, administrar servicios y paquetes, y documentar los procedimientos técnicos mediante GitHub y Markdown.

Estas tareas permiten preparar un entorno seguro y organizado para la futura instalación y administración de sistemas ERP y CRM.

## 2. Datos de la práctica

| Campo | Información |
|---|---|
| Alumno | Wilmer |
| Curso | IFCT0610 |
| Módulo | M1 |
| Sesión | S02 |
| Fecha | 18/12/2026 |
| Sistema anfitrión | Windows 11 |
| Hipervisor | Oracle VirtualBox |
| Sistema invitado | Ubuntu Server 24.04 LTS |
| Servidor | nexo-srv |
| Usuario administrador | nexoadmin |
| Instantánea inicial | m1-01-fin |
| Instantánea final prevista | m1-02-fin |

## 3. Preparación del entorno

Se utiliza la máquina virtual configurada durante el laboratorio S01.

Para acceder al servidor desde PowerShell se utiliza el protocolo SSH:

```powershell
ssh -p 2222 nexoadmin@127.0.0.1
```

Se recomienda disponer de dos sesiones SSH: una principal para realizar las tareas y otra de reserva ante posibles incidencias durante la configuración de sudo.

### Comprobación inicial

```bash
whoami
hostname
pwd
```

Resultado:

```text
[Pegar salida real de la terminal]
```

## 4. Tarea 1 – Reconocimiento del sistema

### 4.1. Información del sistema operativo

```bash
cat /etc/os-release
```

Este comando permite identificar la distribución Linux y la versión instalada.

Resultado:

```text
[Pegar salida real]
```

### 4.2. Jerarquía de directorios

```bash
ls -l /etc | head
ls -l /var/log
df -h
```

| Directorio | Descripción | Ejemplo |
|---|---|---|
| /etc | Almacena archivos de configuración del sistema y sus servicios. | /etc/passwd |
| /var/log | Almacena registros y eventos del sistema. | /var/log/apt |
| /var/lib | Contiene datos persistentes utilizados por aplicaciones y servicios. | /var/lib/dpkg |
| /opt | Permite almacenar aplicaciones adicionales y software empresarial. | /opt/nexo |
| /home | Contiene los directorios personales de los usuarios. | /home/nexoadmin |

### 4.3. Comprobación del almacenamiento

```bash
df -h
```

Este comando permite consultar el tamaño, espacio utilizado y espacio disponible de los sistemas de archivos.

Resultado:

```text
[Pegar salida real]
```

## 5. Tarea 2 – Creación de grupos y usuarios

### 5.1. Creación de grupos

Se crean tres grupos para separar las responsabilidades de los usuarios de Nexo.

```bash
sudo groupadd nexo-admin
sudo groupadd nexo-dev
sudo groupadd nexo-lectura
```

| Grupo | Responsabilidad |
|---|---|
| nexo-admin | Administración de sistemas |
| nexo-dev | Desarrollo de aplicaciones y módulos |
| nexo-lectura | Consulta y auditoría |

### 5.2. Creación de usuarios

```bash
sudo adduser lucia
sudo adduser dani
sudo adduser auditoria
```

Cada usuario dispone de una cuenta independiente y un directorio personal.

Por motivos de seguridad, no se documentan las contraseñas.

### 5.3. Asignación de usuarios a grupos

```bash
sudo usermod -aG nexo-admin lucia
sudo usermod -aG nexo-dev dani
sudo usermod -aG nexo-lectura auditoria
```

El parámetro `-aG` permite añadir un usuario a un grupo secundario sin eliminar los grupos a los que ya pertenece.

| Usuario | Grupo | Rol |
|---|---|---|
| lucia | nexo-admin | Técnica de sistemas |
| dani | nexo-dev | Desarrollador |
| auditoria | nexo-lectura | Consulta y auditoría |

### 5.4. Verificación de usuarios y grupos

```bash
id lucia
id dani
id auditoria
getent group nexo-admin nexo-dev nexo-lectura
```

Resultado:

```text
[Pegar salida real de los comandos]
```

### 5.5. Comprobación adicional del usuario dani

```bash
getent passwd dani
groups dani
ls -ld /home/dani
```

Estas comprobaciones permiten verificar que el usuario existe, pertenece al grupo correspondiente y dispone de un directorio personal.

Resultado:

```text
[Pegar salida real]
```

## 6. Tarea 3 – Directorios y permisos de Nexo

### 6.1. Creación de directorios

```bash
sudo mkdir -p /opt/nexo/scripts /opt/nexo/addons
```

Estructura creada:

```text
/opt/nexo/
├── scripts/
└── addons/
```

El directorio `scripts` está destinado a herramientas de administración, mientras que `addons` se utiliza para almacenar módulos y extensiones de aplicaciones empresariales.

### 6.2. Asignación de propietarios y grupos

```bash
sudo chown root:nexo-admin /opt/nexo /opt/nexo/scripts
sudo chown root:nexo-dev /opt/nexo/addons
```

El comando `chown` permite modificar el propietario y el grupo asociado a un archivo o directorio.

### 6.3. Configuración de permisos

```bash
sudo chmod 2775 /opt/nexo /opt/nexo/scripts /opt/nexo/addons
```

Los permisos de Linux se representan mediante los siguientes valores:

| Permiso | Símbolo | Valor |
|---|---|---|
| Lectura | r | 4 |
| Escritura | w | 2 |
| Ejecución o acceso | x | 1 |

El permiso 2775 se interpreta de la siguiente manera:

| Posición | Valor | Significado |
|---|---|---|
| Especial | 2 | Activa setgid |
| Propietario | 7 | Lectura, escritura y acceso |
| Grupo | 7 | Lectura, escritura y acceso |
| Otros usuarios | 5 | Lectura y acceso, sin escritura |

El permiso especial setgid permite que los archivos nuevos hereden el grupo del directorio donde se crean.

Esta configuración facilita el trabajo colaborativo y evita conceder permisos de escritura a todos los usuarios del sistema.

### 6.4. Verificación de los permisos

```bash
stat -c '%a %A %U:%G %n' /opt/nexo /opt/nexo/scripts /opt/nexo/addons
```

Resultado:

```text
[Pegar salida real]
```

### 6.5. Prueba de escritura con el usuario dani

```bash
sudo -u dani touch /opt/nexo/addons/prueba-dani.txt
```

Se comprueba la existencia del archivo mediante:

```bash
ls -l /opt/nexo/addons
```

Resultado:

```text
[Pegar salida real]
```

El resultado esperado es que el archivo se cree correctamente, tenga como propietario a dani y pertenezca al grupo nexo-dev.

### 6.6. Prueba de escritura con el usuario auditoria

```bash
sudo -u auditoria touch /opt/nexo/addons/prueba-audit.txt
```

Resultado:

```text
[Pegar salida real]
```

El resultado esperado es Permission denied, porque auditoria no dispone de permisos de escritura sobre el directorio addons.

### 6.7. Matriz de permisos

Permisos ordinarios esperados según la configuración del laboratorio, sin utilizar sudo:

| Usuario | /opt/nexo | scripts | addons |
|---|---|---|---|
| root | rwx | rwx | rwx |
| lucia | rwx | rwx | r-x |
| dani | r-x | r-x | rwx |
| auditoria | r-x | r-x | r-x |

Esta configuración permite separar las responsabilidades de administración, desarrollo y consulta.

Los permisos 2775 también permiten que otros usuarios locales consulten los directorios. En un entorno de producción podría utilizarse una política más restrictiva.

## 7. Tarea 4 – Configuración de sudo

### 7.1. Creación de la regla de administración

```bash
sudo visudo -f /etc/sudoers.d/nexo-admin
```

Contenido del archivo:

```text
# Técnicos de sistemas de Nexo: servicios, registros y paquetes
%nexo-admin ALL=(root) /usr/bin/systemctl, /usr/bin/journalctl, /usr/bin/apt
```

Esta regla autoriza a los miembros del grupo nexo-admin a ejecutar los comandos indicados como root.

Se utiliza visudo porque permite validar la sintaxis antes de guardar la configuración y reduce el riesgo de introducir errores en sudoers.

### 7.2. Visualización y validación del archivo

```bash
sudo cat /etc/sudoers.d/nexo-admin
sudo visudo -cf /etc/sudoers.d/nexo-admin
sudo visudo -c
```

Resultado:

```text
[Pegar salida real]
```

### 7.3. Comprobación de los permisos de lucia

```bash
sudo -l -U lucia
```

Resultado:

```text
[Pegar salida real]
```

### 7.4. Prueba de un comando autorizado

```bash
su - lucia
sudo systemctl status ssh.socket --no-pager
```

Resultado:

```text
[Pegar salida real]
```

El comando debe estar autorizado porque systemctl está incluido en la regla sudoers.

### 7.5. Prueba de un comando no autorizado

```bash
sudo cat /etc/shadow
```

Resultado:

```text
[Pegar mensaje real de denegación]
```

Se espera que el sistema deniegue la ejecución directa del comando porque cat no está incluido en la regla.

Para regresar al usuario administrador:

```bash
exit
```

### 7.6. Consideraciones de seguridad

El principio de mínimo privilegio consiste en conceder únicamente los permisos necesarios para realizar una tarea.

La configuración propuesta por el laboratorio restringe los nombres de los comandos autorizados, pero no sus argumentos.

En un entorno de producción sería necesario limitar las operaciones permitidas, ya que apt, systemctl y journalctl ejecutados como root pueden permitir acciones administrativas más amplias de las previstas.

## 8. Tarea 5 – Paquetes, servicios, registros y hora

### 8.1. Actualización de los repositorios

```bash
sudo apt update
```

Este comando actualiza la información sobre los paquetes disponibles en los repositorios de Ubuntu.

### 8.2. Instalación de herramientas

```bash
sudo apt install -y htop git curl tree
```

| Herramienta | Utilidad |
|---|---|
| htop | Monitorización de procesos, CPU y memoria |
| git | Control de versiones |
| curl | Peticiones HTTP y comprobación de APIs |
| tree | Visualización de estructuras de directorios |

### 8.3. Verificación de paquetes

```bash
htop --version
git --version
curl --version
tree --version
```

Resultado:

```text
[Pegar versiones instaladas]
```

### 8.4. Información del paquete Git

```bash
apt show git 2>/dev/null | head -5
```

Resultado:

```text
[Pegar salida real]
```

### 8.5. Comprobación del servicio cron

```bash
systemctl status cron --no-pager
```

Cron permite programar la ejecución automática de tareas, como copias de seguridad, generación de informes o mantenimiento de aplicaciones empresariales.

Resultado:

```text
[Pegar salida real]
```

El estado esperado es active (running).

### 8.6. Consulta de registros SSH

```bash
sudo journalctl -u ssh -n 20 --no-pager
```

El comando journalctl permite consultar los registros del sistema y facilita el diagnóstico de incidencias relacionadas con los servicios.

Resultado:

```text
[Pegar registros relevantes, eliminando información sensible]
```

### 8.7. Configuración de la zona horaria

```bash
sudo timedatectl set-timezone Europe/Madrid
timedatectl
```

Una configuración horaria correcta facilita la interpretación de registros y la programación de tareas automáticas.

Resultado:

```text
[Pegar salida real]
```

## 9. Tarea 6 – Repositorio GitHub

El repositorio ifct0610 está destinado a almacenar la documentación técnica de las prácticas del curso.

Estructura prevista:

```text
ifct0610/
├── README.md
└── m1/
    ├── d01/
    │   └── ficha-instalacion.md
    └── d02/
        └── administracion-basica.md
```

### Control de versiones

Se utiliza GitHub para mantener un historial de los cambios realizados en la documentación.

Mensajes de commit propuestos:

| Commit | Descripción |
|---|---|
| docs: documentar objetivos y sesiones del curso | Actualización del README |
| docs: añadir ficha de instalación del laboratorio S01 | Documentación de la instalación |
| docs: documentar administración básica del laboratorio S02 | Documentación de administración Linux |

### Repositorio

URL: https://github.com/TU-USUARIO/ifct0610

## 10. Tarea 7 – Comprobación final

Se realizan las siguientes comprobaciones para verificar la configuración del servidor.

### Grupos

```bash
getent group nexo-admin nexo-dev nexo-lectura
```

### Directorios y permisos

```bash
stat -c '%A %U:%G %n' /opt/nexo /opt/nexo/scripts /opt/nexo/addons
```

### Permisos sudo

```bash
sudo -l -U lucia | tail -3
```

### Zona horaria

```bash
timedatectl | grep "Time zone"
```

Resultado:

```text
[Pegar salida real de las comprobaciones finales]
```

## 11. Refuerzo – Permisos y registros

### 11.1. Comparación entre chmod 750 y chmod 755

```bash
touch ~/prueba-permisos.txt
chmod 750 ~/prueba-permisos.txt
ls -l ~/prueba-permisos.txt

chmod 755 ~/prueba-permisos.txt
ls -l ~/prueba-permisos.txt
```

| Permiso | Propietario | Grupo | Otros |
|---|---|---|---|
| 750 | rwx | r-x | --- |
| 755 | rwx | r-x | r-x |

La diferencia principal es que con 755 los demás usuarios disponen de permisos de lectura y ejecución sobre el archivo, mientras que con 750 no tienen permisos.

Resultado:

```text
[Pegar salida real]
```

### 11.2. Consulta de errores del sistema

```bash
sudo journalctl -p err -b --no-pager
```

Este comando permite consultar los errores registrados durante el arranque actual.

Resultado:

```text
[Pegar el primer error o indicar que no existen entradas]
```

Análisis:

[Explicar con mis propias palabras el error encontrado, su significado y si requiere alguna actuación].

## 12. Ampliación – Script de monitorización

Se propone crear un script Bash para consultar información básica del servidor.

### 12.1. Creación del script

```bash
sudo nano /opt/nexo/scripts/estado.sh
```

Contenido:

```bash
#!/bin/bash

echo "===================================="
echo "     NEXO - ESTADO DEL SERVIDOR"
echo "===================================="

echo "Nombre del servidor:"
hostname

echo "Fecha y hora:"
date

echo "Espacio disponible:"
df -h /

echo "Estado de SSH:"
systemctl is-active ssh.socket

echo "Estado de CRON:"
systemctl is-active cron

echo "===================================="
```

### 12.2. Configuración de permisos

```bash
sudo chown root:nexo-admin /opt/nexo/scripts/estado.sh
sudo chmod 750 /opt/nexo/scripts/estado.sh
```

### 12.3. Validación y ejecución

```bash
sudo bash -n /opt/nexo/scripts/estado.sh
sudo -u lucia /opt/nexo/scripts/estado.sh
```

Resultado:

```text
[Pegar salida real del script]
```

El script permite automatizar la consulta de información básica y del estado de los servicios del servidor.

## 13. Incidencias y resolución

| Incidencia | Causa | Solución |
|---|---|---|
| [Incidencia real] | [Causa identificada] | [Solución aplicada] |

Si no se han producido incidencias, indicar que la práctica se ha desarrollado sin errores inesperados.

El mensaje Permission denied obtenido durante las pruebas de auditoría no se considera una incidencia, ya que forma parte de las comprobaciones previstas.

## 14. Instantánea final

Una vez completadas las tareas y verificaciones, se apaga el servidor mediante:

```bash
sudo poweroff
```

Desde VirtualBox se debe crear la instantánea:

| Parámetro | Valor |
|---|---|
| Máquina virtual | nexo-srv |
| Instantánea anterior | m1-01-fin |
| Instantánea final | m1-02-fin |
| Estado | [Pendiente / Creada] |

La instantánea permite conservar la configuración del servidor y recuperar este punto de trabajo si se producen errores durante futuras prácticas.

## 15. Evidencias

- Reconocimiento del sistema operativo.
- Creación de usuarios y grupos.
- Configuración de propietarios y permisos.
- Pruebas de escritura de dani y auditoria.
- Validación del archivo sudoers.
- Comprobación de permisos sudo.
- Instalación de paquetes.
- Estado de los servicios.
- Configuración de la zona horaria.
- Script de monitorización.
- Instantánea final.
- Historial de commits.

## 16. Conclusiones

Esta práctica permite comprender cómo se administran usuarios, grupos, permisos y servicios en un servidor Linux.

La separación de responsabilidades facilita la organización del trabajo y contribuye a mejorar la seguridad de las aplicaciones empresariales.

También permite adquirir conocimientos sobre automatización mediante Bash, diagnóstico de incidencias, gestión de paquetes y documentación técnica mediante GitHub.

Estos conocimientos son aplicables a la instalación, administración y mantenimiento de sistemas ERP y CRM, así como al despliegue de aplicaciones empresariales desarrolladas con .NET, Angular y bases de datos.
