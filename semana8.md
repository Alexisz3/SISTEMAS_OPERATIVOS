# Grupo 1 · Configuración de la red y administración de usuarios y grupos

**Integrantes:** Alexis Patiño  
**Materia:** Sistemas Operativos · Semana 8 · Ubuntu Server

## 1. Introducción

En un instituto, una computadora necesita encontrar al servidor para comunicarse con él. Una vez dentro del servidor, cada persona necesita permisos para trabajar con sus archivos. En este informe explicamos ambas tareas.

## 2. Objetivos

- Identificar los datos que necesita un servidor para conectarse a una red.
- Explicar cómo organizar cuentas y dar acceso a una carpeta mediante un grupo.

## 3. ¿Qué es y cómo funciona?

### La red

Imaginemos un servidor con estos datos de ejemplo.

| Dato | Explicación sencilla |
|---|---|
| Interfaz de red | Es la conexión física o virtual que usa el equipo. En Ubuntu puede llamarse `enp0s3`. |
| Dirección IP | Identifica una interfaz dentro de la red. La del servidor podría ser `192.168.1.20`. |
| Máscara | Indica qué parte de la IP identifica la red. Con `/24` (máscara `255.255.255.0`), los equipos del ejemplo comparten los primeros tres números. |
| Puerta de enlace | Es el equipo al que se envían los datos que van hacia otras redes. Suele ser el router, por ejemplo `192.168.1.1`. |
| DNS | Traduce nombres como `ubuntu.com` a direcciones IP, para que las personas puedan usar nombres fáciles de recordar. |

**Esquema**

```text
PC del aula (.30) ── red local ── servidor (.20)
                         │
                    router (.1) ── Internet
```

Con **DHCP**, el servidor recibe automáticamente su IP y otros datos de red. Es cómodo para una máquina de práctica. Con **IP estática**, el administrador escribe esos datos y la dirección se mantiene mientras conserve esa configuración. Es útil si otros equipos necesitan encontrar siempre al servidor en la misma dirección. [Documentación de Ubuntu sobre redes](https://ubuntu.com/server/docs/explanation/networking/configuring-networks/)

### Los cuatro modos de red de VirtualBox

| Modo | Cuándo conviene |
|---|---|
| NAT | Para que la máquina virtual salga a Internet usando la conexión del anfitrión, por ejemplo para descargar paquetes. |
| Puente | Para que la máquina virtual aparezca como un equipo más de la red física y otros equipos del aula puedan conectarse a ella. |
| Red interna | Para comunicar máquinas virtuales conectadas a la misma red interna y hacer una práctica aislada. |
| Solo anfitrión | Para conectar la computadora física con sus máquinas virtuales, incluso sin Internet. |

Fuente: [Manual de redes de VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)

### Usuarios, grupos y permisos

**Root** es la cuenta con control total del sistema. Un **usuario normal** tiene su propia cuenta y trabaja con los permisos que le corresponden. Un **usuario de servicio** es una cuenta que utiliza un programa para funcionar, como un servidor web. Un **grupo** reúne usuarios para poder darles permisos en conjunto.

Cada archivo o carpeta tiene un propietario y un grupo. Ubuntu distingue los permisos del propietario, del grupo y de los demás. En un archivo, `r` permite leer, `w` modificar y `x` ejecutar. En una carpeta, `r` permite listar nombres, `x` entrar y `w` junto con `x` permite crear o quitar entradas. Con `sudo`, un usuario autorizado puede ejecutar una orden con privilegios de administrador. [Guía de usuarios de Ubuntu](https://documentation.ubuntu.com/server/how-to/security/user-management/)

## 4. Paquetes, comandos y configuración

En Ubuntu Server se suelen encontrar `netplan.io` para configurar la red, `iproute2` para consultarla y `iputils-ping` para probar la comunicación. Para las cuentas se usan herramientas de los paquetes `adduser` y `passwd`. Esta investigación se puede hacer sin instalar paquetes.

| Comando o archivo | Qué hace |
|---|---|
| `ip a` | Muestra las interfaces y sus direcciones IP. |
| `ip route` | Muestra las rutas. La línea que empieza con `default` indica la salida hacia otras redes. |
| `ping -c 3 192.168.1.1` | Envía tres mensajes de prueba al router del ejemplo y muestra si responde. |
| `hostnamectl` | Muestra el nombre del equipo y datos del sistema. |
| `/etc/netplan/*.yaml` | Son los archivos donde se describe la configuración de red. |
| `sudo netplan apply` | Aplica la configuración escrita en esos archivos. |
| `/etc/passwd` | Guarda datos de las cuentas, como el nombre, el identificador y la carpeta personal. |
| `/etc/shadow` | Guarda información protegida sobre contraseñas, como sus hashes y datos de caducidad. |
| `/etc/group` | Registra los grupos locales y sus miembros adicionales. |
| `sudo adduser ana` | Crea la cuenta de Ana y solicita una contraseña. |
| `sudo passwd ana` | Cambia la contraseña de Ana. Para cambiar la propia se usa `passwd`. |
| `sudo groupadd docentes` | Crea el grupo docentes. |
| `sudo usermod -aG docentes ana` | Añade a Ana al grupo y conserva sus otros grupos. |
| `id ana` | Muestra el identificador y los grupos de Ana. |
| `sudo deluser ana docentes` | Quita a Ana de ese grupo. |
| `sudo deluser ana` | Elimina la cuenta local. Por defecto conserva su carpeta personal. |
| `sudo groupmod -n profesores docentes` | Cambia el nombre del grupo de docentes a profesores. |
| `sudo groupdel docentes` | Elimina un grupo llamado docentes cuando ya no se necesita. |
| `chown` | Cambia el propietario, el grupo o ambos. |
| `chmod` | Cambia los permisos de un archivo o carpeta. |

## 5. Ejemplo de uso

El instituto quiere que los equipos del aula encuentren el servidor en una dirección fija y que los docentes puedan guardar material en una carpeta local del servidor.

1. **Identificar la interfaz.** Con `ip a` se busca su nombre. En este ejemplo es `enp0s3`. Se supone que la dirección `192.168.1.20` está libre, fuera del rango que reparte DHCP, y que el router también ofrece DNS.
2. **Configurar la dirección.** El administrador edita el archivo de Netplan que corresponde a la interfaz. Estos valores ilustran la red del esquema y deben adaptarse a la red real.

   ```yaml
   network:
     version: 2
     ethernets:
       enp0s3:
         dhcp4: false
         addresses: [192.168.1.20/24]
         routes:
           - to: default
             via: 192.168.1.1
         nameservers:
           addresses: [192.168.1.1]
   ```

3. **Comprobar la red.** Se puede probar el cambio con `sudo netplan try`, que permite confirmarlo o volver atrás. Tras aplicar la configuración, `ip a` debe mostrar la IP elegida e `ip route` debe mostrar la salida por el router.
4. **Preparar el acceso.** El administrador crea la cuenta y el grupo, añade a Ana y prepara una carpeta.

   ```bash
   sudo adduser ana
   sudo groupadd docentes
   sudo usermod -aG docentes ana
   sudo mkdir /srv/material
   sudo chown root:docentes /srv/material
   sudo chmod 2770 /srv/material
   ```

5. **Comprobar los permisos.** Ana inicia una sesión nueva. Ejecuta `id` para comprobar que aparece el grupo docentes y `touch /srv/material/guia.txt` para crear un archivo vacío. En `2770`, los dos sietes dan acceso completo al propietario y al grupo. El cero deja fuera a los demás usuarios normales. El dos hace que los archivos nuevos hereden el grupo de la carpeta.

## 6. Seguridad y buenas prácticas

- Dar una cuenta a cada persona y usar contraseñas distintas.
- Reservar `sudo` para tareas administrativas. Para guardar material, Ana solo necesita pertenecer al grupo adecuado.
- Anotar la configuración de red anterior antes de cambiarla para poder recuperarla.

## 7. Problemas comunes y soluciones

| Problema | Qué revisar |
|---|---|
| La IP configurada no aparece. | Comparar el nombre de la interfaz con `ip a` y revisar los espacios del archivo YAML. |
| Hay conexión por IP, pero fallan los nombres. | Comprobar si el DNS configurado es correcto y responde. |
| Ana no puede crear archivos. | Iniciar una sesión nueva, revisar sus grupos con `id` y los permisos de la carpeta con `ls -ld /srv/material`. |

## 8. Mi aporte personal

Investigué cómo se conecta un servidor Ubuntu a la red y cómo se da permiso a un grupo para usar una carpeta. Aprendí que con `ip a` puedo ver qué dirección IP tiene el servidor. También entendí que, si llega una nueva docente, puedo añadir su cuenta al grupo `docentes` para que use la carpeta de materiales sin darle permisos de administrador.

## 9. Conclusiones

La dirección IP ayuda a encontrar el servidor, la puerta de enlace permite llegar a otras redes y el DNS permite usar nombres. Dentro del servidor, los grupos facilitan el trabajo del administrador. Por ejemplo, si llega otra docente, basta con añadir su cuenta al grupo para darle acceso a la carpeta del equipo.

## 10. Referencias

- [Ubuntu Server · Configuración de redes](https://ubuntu.com/server/docs/explanation/networking/configuring-networks/)
- [Ubuntu Server · Administración de usuarios](https://documentation.ubuntu.com/server/how-to/security/user-management/)
- [Oracle VirtualBox · Modos de red](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
