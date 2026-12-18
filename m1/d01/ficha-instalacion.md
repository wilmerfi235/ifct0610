# S01 – Instalación y configuración de Ubuntu Server

## 1. Objetivo de la práctica

Instalar y configurar un servidor Linux mediante una máquina virtual, preparar el acceso remoto mediante SSH y establecer un entorno de trabajo para las siguientes prácticas de instalación, configuración y administración de sistemas ERP y CRM.

## 2. Datos del alumno

| Campo | Información |
|---|---|
| Alumno | Wilmer |
| Curso | IFCT0610 |
| Módulo | M1 |
| Sesión | S01 |
| Práctica | Instalación y configuración de Ubuntu Server |
| Fecha | 15/12/2026 |

## 3. Características del equipo anfitrión

| Característica | Configuración |
|---|---|
| Sistema operativo | Windows 11 |
| Fabricante | Samsung |
| Modelo | 750XGK |
| Procesador | Intel Core i7-1355U |
| Núcleos físicos | 10 |
| Procesadores lógicos | 12 |
| Virtualización | Habilitada |
| Espacio libre inicial | 691,09 GB aproximadamente |
| Hipervisor | Oracle VirtualBox 7.2 |

## 4. Configuración de la máquina virtual

Se creó una máquina virtual para disponer de un servidor Linux independiente del sistema operativo anfitrión.

| Parámetro | Configuración |
|---|---|
| Nombre | nexo-srv |
| Sistema operativo | Ubuntu Server 24.04 LTS |
| Arquitectura | 64 bits |
| Memoria RAM | 4096 MB |
| Procesadores virtuales | 2 |
| Disco virtual | 40 GB |
| Formato de disco | VDI |
| Almacenamiento | Reserva dinámica |
| Adaptador de red | NAT |
| Cable conectado | Sí |

## 5. Descarga y verificación de Ubuntu Server

Se descargó la imagen ISO de Ubuntu Server 24.04.5 LTS.

Antes de realizar la instalación, se comprobó su integridad mediante el algoritmo SHA-256.

Esta comprobación permite verificar que el archivo descargado no está dañado y coincide con la imagen oficial.

**Evidencia:** captura de la comprobación SHA-256.

## 6. Instalación del sistema operativo

Durante la instalación se utilizaron los siguientes parámetros:

| Parámetro | Valor |
|---|---|
| Idioma | English |
| Teclado | Spanish |
| Tipo de instalación | Ubuntu Server |
| Configuración de red | DHCP |
| Almacenamiento | Disco completo |
| LVM | Habilitado |
| Cifrado del disco | No |
| Nombre del servidor | nexo-srv |
| Usuario administrador | nexoadmin |
| OpenSSH Server | Instalado |
| Autenticación SSH | Contraseña |

Por motivos de seguridad, no se incluyen las contraseñas utilizadas durante la instalación.

## 7. Configuración de red y acceso SSH

Se configuró el adaptador de red de VirtualBox en modo NAT.

Para permitir el acceso desde Windows 11 al servidor Ubuntu, se creó una regla de redirección de puertos.

| Parámetro | Valor |
|---|---|
| Nombre de la regla | SSH |
| Protocolo | TCP |
| IP anfitrión | 127.0.0.1 |
| Puerto anfitrión | 2222 |
| IP invitado | Asignada mediante DHCP |
| Puerto invitado | 22 |

La conexión SSH permite administrar el servidor de forma remota desde PowerShell sin necesidad de utilizar directamente la consola de VirtualBox.

Comando de conexión:

```powershell
ssh -p 2222 nexoadmin@127.0.0.1
```

**Evidencia:** captura de la conexión SSH establecida correctamente.

## 8. Actualización del sistema

Después de instalar Ubuntu, se actualizaron los repositorios y los paquetes del sistema.

```bash
sudo apt update
sudo apt full-upgrade -y
```

Mantener actualizado el sistema operativo permite corregir errores, incorporar mejoras y aplicar actualizaciones de seguridad.

## 9. Configuración de la zona horaria

Se configuró la zona horaria correspondiente a Madrid.

```bash
sudo timedatectl set-timezone Europe/Madrid
```

Para verificar la configuración:

```bash
timedatectl
```

Una configuración horaria correcta facilita la interpretación de registros, la programación de tareas y el diagnóstico de incidencias.

## 10. Comprobaciones del sistema

### 10.1. Información del servidor

```bash
hostnamectl
```

Permite consultar el nombre del servidor, el sistema operativo, la arquitectura y otros datos del sistema.

### 10.2. Configuración de red

```bash
ip a
```

La máquina virtual obtuvo una dirección IP mediante DHCP en la red NAT de VirtualBox.

Dirección IP observada durante la práctica:

```text
10.0.2.15/24
```

### 10.3. Espacio disponible

```bash
df -h
```

Permite consultar el espacio utilizado y disponible en los sistemas de archivos.

### 10.4. Memoria RAM

```bash
free -h
```

Permite consultar la memoria total, utilizada y disponible del servidor.

### 10.5. Servicio SSH

```bash
systemctl status ssh.socket --no-pager
```

Se comprobó que el socket SSH estaba activo.

### 10.6. Identificación del usuario

```bash
whoami
hostname
```

Resultado:

```text
nexoadmin
nexo-srv
```

## 11. Incidencias y resolución

### Incidencia 1: virtualización deshabilitada

Inicialmente, la virtualización del procesador estaba deshabilitada.

Se habilitó desde la configuración del firmware del equipo y posteriormente se comprobó su estado desde Windows 11.

### Incidencia 2: conexión SSH interrumpida

Después de realizar cambios en el sistema, se produjo un error de conexión SSH.

```text
kex_exchange_identification: read: Connection reset
Connection reset by 127.0.0.1 port 2222
```

Se revisó la configuración del adaptador NAT, la redirección de puertos y el estado de los servicios del servidor.

Finalmente, se recuperó el acceso mediante SSH.

### Incidencia 3: servicio de espera de red

Se detectó una incidencia relacionada con el servicio:

```text
systemd-networkd-wait-online.service
```

Se revisó la configuración de red y el estado del servicio mediante systemctl.

Después de realizar las comprobaciones y reiniciar el servidor, se verificó su funcionamiento.

### Incidencia 4: aviso de conectividad de Ubuntu

Durante el inicio de sesión apareció el siguiente aviso:

```text
Failed to connect to https://changelogs.ubuntu.com/meta-release-lts.
Check your Internet connection or proxy settings.
```

Para comprobar la conectividad se ejecutaron:

```bash
ping -c 4 ubuntu.com
sudo apt update
```

Ambas comprobaciones permitieron verificar que el servidor tenía conectividad y podía acceder a los repositorios de paquetes.

## 12. Tareas de refuerzo

### Consulta del manual de APT

```bash
man apt
```

APT is a package management tool used to install, update and remove software packages on Ubuntu and other Debian-based Linux distributions.

The `apt update` command updates the list of available packages, while `apt upgrade` installs available updates for installed packages.

## 13. Creación de la instantánea

Una vez finalizada la instalación y las comprobaciones iniciales, se apagó el servidor mediante:

```bash
sudo poweroff
```

Desde VirtualBox se creó la siguiente instantánea:

| Parámetro | Valor |
|---|---|
| Máquina virtual | nexo-srv |
| Nombre de la instantánea | m1-01-fin |
| Objetivo | Conservar el estado inicial del servidor configurado |

La instantánea permite recuperar el estado de la máquina virtual en caso de errores durante las siguientes prácticas.

## 14. Evidencias

- Virtualización habilitada.
- Verificación SHA-256 de la imagen ISO.
- Configuración de la máquina virtual.
- Información del sistema mediante hostnamectl.
- Configuración de red.
- Conexión SSH desde PowerShell.
- Comprobación del servicio SSH.
- Instantánea m1-01-fin.

## 15. Conclusiones

Durante esta práctica he aprendido a instalar y configurar un servidor Ubuntu mediante VirtualBox, administrar su configuración básica y establecer una conexión remota utilizando SSH.

También he adquirido conocimientos sobre virtualización, configuración de redes NAT, gestión de paquetes, servicios Linux y resolución de incidencias.

Este entorno servirá como base para las siguientes prácticas de administración, instalación y configuración de sistemas ERP y CRM.
