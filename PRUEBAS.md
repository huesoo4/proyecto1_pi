# Informe de pruebas

Pruebas de las tres modificaciones del proyecto. Cada modificación está en su rama y los cambios se acumulan, así que todas se prueban sobre `main`:

| Modificación | Rama | Qué añade |
|---|---|---|
| 1 | [`modificacion1`](https://github.com/huesoo4/proyecto1_pi/tree/modificacion1) | Dos servidores web detrás de un balanceador HAProxy (contenedor LXC de Incus) |
| 2 | [`modificacion2`](https://github.com/huesoo4/proyecto1_pi/tree/modificacion2) | El balanceador hace de router: los servidores salen de la red NAT y quedan solo en la red de datos, con cortafuegos iptables |
| 3 | [`modificacion3`](https://github.com/huesoo4/proyecto1_pi/tree/modificacion3) | Nextcloud en dos servidores que comparten base de datos y ficheros (NFS) |

**Antes de empezar** (ya forma parte de las comprobaciones comunes):

- El escenario se ha creado desde un clon limpio con `tofu apply` (en `opentofu/`) y `ansible-playbook site.yaml` (en `ansible/`).
- `/etc/hosts` del equipo tiene la línea que da `tofu output -raw etc_hosts`, por ejemplo `192.168.160.X www.hueso.org nextcloud.hueso.org`.
- Las órdenes se lanzan desde el equipo, **en el directorio `ansible/` del clon**: las órdenes `ansible` usan el inventario que genera OpenTofu y llegan a los servidores saltando por el balanceador. Así no hace falta conocer ninguna IP que cambie.
- Las órdenes `ansible` no usan los módulos `command` ni `shell`: cada comprobación usa el módulo de Ansible que le corresponde (`service`, `iptables`, `setup`, `uri`, `wait_for`, `fetch`). Las que comprueban un estado sin cambiarlo se lanzan en modo comprobación (`-C`): `SUCCESS` con `"changed": false` significa que lo que se pide ya está así en la máquina.

---

## Modificación 1: Dos servidores web detrás de HAProxy

**Qué demuestra:** HAProxy reparte las peticiones a `www.hueso.org` entre `server-web1` y `server-web2`, y si uno de ellos cae la aplicación sigue funcionando con el otro.

### 1.1. HAProxy tiene los dos servidores web y reparte entre ellos

**Dónde:** en el equipo.

**Orden:**

```bash
curl -s -u admin:asdasd 'http://www.hueso.org:8404/;csv' | cut -d, -f2,18 | grep server-web
for i in 1 2 3 4; do curl -sI http://www.hueso.org | grep -i -e '^HTTP' -e '^x-servidor'; done
```

**Resultado esperado:**

- La página de estadísticas de HAProxy tiene los dos servidores en marcha:
  ```
  server-web1,UP
  server-web2,UP
  ```
- Las cuatro peticiones responden `HTTP/1.1 200 OK` y la cabecera `X-Servidor` va alternando entre los dos servidores: `server-web1`, `server-web2`, `server-web1`, `server-web2` (o empezando por `server-web2`).

### 1.2. Con un servidor web caído la aplicación sigue respondiendo

**Dónde:** en el equipo.

**Orden:**

```bash
ansible server-web1 -b -m ansible.builtin.service -a "name=apache2 state=stopped"
sleep 8    # HAProxy comprueba cada 2 s y da un servidor por caído tras 3 fallos
curl -s -u admin:asdasd 'http://www.hueso.org:8404/;csv' | cut -d, -f2,18 | grep server-web
for i in 1 2 3 4; do curl -sI http://www.hueso.org | grep -i -e '^HTTP' -e '^x-servidor'; done
ansible server-web1 -b -m ansible.builtin.service -a "name=apache2 state=started"
```

**Resultado esperado:**

- `ansible` responde `server-web1 | CHANGED => {` con `"name": "apache2"` y `"state": "stopped"` al parar Apache, y con `"state": "started"` al arrancarlo.
- HAProxy ha detectado la caída:
  ```
  server-web1,DOWN
  server-web2,UP
  ```
- Las cuatro peticiones responden `HTTP/1.1 200 OK`, todas con `X-Servidor: server-web2`. Ningún `502` ni `503`.

---

## Modificación 2: El balanceador como router y cortafuegos en los servidores

**Qué demuestra:** los servidores ya no están en la red NAT: solo tienen la IP estática de la red de datos y salen a internet a través del balanceador, que hace NAT. Cada servidor tiene un cortafuegos con política `DROP` que solo deja pasar lo que necesita, así que una conexión que no corresponde se rechaza aunque venga de dentro de la red de datos.

### 2.1. Los servidores solo están en la red de datos y salen a internet por el balanceador

**Dónde:** en el equipo (las órdenes se ejecutan en `balanceador` y en `server-web1`).

**Orden:**

```bash
# Regla de NAT del balanceador (modo comprobación: no la crea si falta)
ansible balanceador -b -C -m ansible.builtin.iptables -a "table=nat chain=POSTROUTING source=10.0.50.0/24 out_interface=eth0 jump=MASQUERADE"
# Direcciones IPv4 y puerta de enlace de server-web1
ansible server-web1 -m ansible.builtin.setup -a "filter=ansible_all_ipv4_addresses,ansible_default_ipv4"
# Política por defecto del cortafuegos de server-web1 (modo comprobación: no la cambia)
for c in INPUT FORWARD OUTPUT; do ansible server-web1 -b -C -m ansible.builtin.iptables -a "chain=$c policy=DROP"; done
# server-web1 llega a internet
ansible server-web1 -m ansible.builtin.uri -a "url=http://deb.debian.org/debian/"
```

**Resultado esperado:**

- En el balanceador ya está la regla de NAT de la red de datos (`-A POSTROUTING -s 10.0.50.0/24 -o eth0 -j MASQUERADE`), así que el módulo no tendría que añadirla:
  ```
  balanceador | SUCCESS => {
      ...
      "changed": false,
      ...
      "rule": "-s 10.0.50.0/24 -j MASQUERADE -o eth0",
      ...
  }
  ```
  Si la regla faltara respondería `CHANGED` (sin añadirla, por el modo comprobación).
- `server-web1` solo tiene la IP de la red de datos (ninguna `192.168.160.x`) y su puerta de enlace es el balanceador:
  ```
  server-web1 | SUCCESS => {
      "ansible_facts": {
          "ansible_all_ipv4_addresses": [
              "10.0.50.3"
          ],
          "ansible_default_ipv4": {
              "address": "10.0.50.3",
              "gateway": "10.0.50.1",
              "interface": "ens3",
              ...
          },
          ...
      },
      "changed": false
  }
  ```
- Las tres cadenas del cortafuegos descartan por defecto: las tres respuestas son `server-web1 | SUCCESS` con `"changed": false` (y `"chain": "INPUT"`, `"FORWARD"` u `"OUTPUT"`). Con otra política respondería `CHANGED`.
- Aun así, `server-web1` llega a internet a través del balanceador:
  ```
  server-web1 | SUCCESS => {
      ...
      "status": 200,
      "url": "http://deb.debian.org/debian/"
      ...
  }
  ```

### 2.2. El cortafuegos rechaza las conexiones que no corresponden

**Dónde:** en el equipo (las órdenes se ejecutan en `balanceador` y en `server-web1`).

**Orden:**

```bash
# El balanceador está en la red de datos pero no es cliente de la base de datos
ansible balanceador -m ansible.builtin.wait_for -a "host=10.0.50.2 port=3306 timeout=3"
# server-web1 sí es cliente de server-db...
ansible server-web1 -m ansible.builtin.wait_for -a "host=10.0.50.2 port=3306 timeout=3"
# ...pero no de la base de datos de Nextcloud (server-db-nextcloud)
ansible server-web1 -m ansible.builtin.wait_for -a "host=10.0.50.7 port=3306 timeout=3"
```

`wait_for` intenta conectar al puerto desde la máquina de origen durante 3 segundos: si lo consigue el puerto está abierto y, si se acaba el tiempo, está cerrado. Cuando está cerrado, Ansible escribe además antes de la respuesta `[ERROR]: Task failed: Module failed: Timeout when waiting for ...` y la orden termina con código de salida 2: es lo esperado.

**Resultado esperado:**

| Origen | Destino | Salida |
|---|---|---|
| `balanceador` | `server-db` (10.0.50.2:3306) | `balanceador \| FAILED! => {... "msg": "Timeout when waiting for 10.0.50.2:3306"}` (lo descarta la entrada de `server-db`) |
| `server-web1` | `server-db` (10.0.50.2:3306) | `server-web1 \| SUCCESS => {... "port": 3306, "state": "started"}` |
| `server-web1` | `server-db-nextcloud` (10.0.50.7:3306) | `server-web1 \| FAILED! => {... "msg": "Timeout when waiting for 10.0.50.7:3306"}` (lo descarta la salida de `server-web1` y la entrada de `server-db-nextcloud`) |

---

## Modificación 3: Nextcloud en dos servidores con base de datos y ficheros compartidos

**Qué demuestra:** HAProxy envía `nextcloud.hueso.org` a los dos servidores de Nextcloud, que son la misma instancia ya instalada. Como comparten la base de datos y el directorio de ficheros por NFS (en `server-db-nextcloud`), un fichero subido a través de un servidor se puede leer desde el otro.

### 3.1. Nextcloud está instalado y lo sirven los dos servidores

**Dónde:** en el equipo.

**Orden:**

```bash
for i in 1 2; do curl -s -D - http://nextcloud.hueso.org/status.php | grep -i -e '^x-servidor' -e installed; done
curl -sI http://www.hueso.org | grep -i '^x-servidor'
```

**Resultado esperado:**

- Las dos peticiones a `nextcloud.hueso.org` las atiende un servidor distinto (`X-Servidor: server-nextcloud1` y `X-Servidor: server-nextcloud2`) y los dos dan Nextcloud instalado, sin mantenimiento y en la versión fijada:
  ```
  X-Servidor: server-nextcloud1
  {"installed":true,"maintenance":false,"needsDbUpgrade":false,"version":"35.0.3...","versionstring":"35.0.3",...,"productname":"Nextcloud",...}
  X-Servidor: server-nextcloud2
  {"installed":true,"maintenance":false,"needsDbUpgrade":false,"version":"35.0.3...","versionstring":"35.0.3",...,"productname":"Nextcloud",...}
  ```
- `www.hueso.org` sigue yendo a los servidores del guestbook (`X-Servidor: server-web1` o `server-web2`): HAProxy separa las aplicaciones por el nombre.

### 3.2. Un fichero subido a través de un servidor se lee desde el otro

**Dónde:** en el equipo (el `fetch` se ejecuta en `server-db-nextcloud`).

**Orden:**

```bash
U=http://nextcloud.hueso.org/remote.php/dav/files/admin/prueba.txt
echo "subido por server-nextcloud1" > /tmp/prueba.txt
# Se sube forzando server-nextcloud1 con la cookie de HAProxy...
curl -s -u admin:asdasd -b SERVIDOR=server-nextcloud1 -T /tmp/prueba.txt -w '%{http_code} %header{x-servidor}\n' $U
# ...y se descarga forzando server-nextcloud2
curl -s -u admin:asdasd -b SERVIDOR=server-nextcloud2 -w '%{http_code} %header{x-servidor}\n' $U
# El fichero está en el directorio que se comparte por NFS: se trae al equipo y se compara
rm -f /tmp/prueba-nfs.txt
ansible server-db-nextcloud -b -m ansible.builtin.fetch -a "src=/srv/nextcloud/admin/files/prueba.txt dest=/tmp/prueba-nfs.txt flat=true"
cat /tmp/prueba-nfs.txt
diff /tmp/prueba.txt /tmp/prueba-nfs.txt && echo iguales
```

**Resultado esperado:**

```
201 server-nextcloud1
subido por server-nextcloud1
200 server-nextcloud2
server-db-nextcloud | CHANGED => {
    "changed": true,
    "checksum": "443b9bc56465af898faf3feca6938962daf4c2aa",
    "dest": "/tmp/prueba-nfs.txt",
    "md5sum": "48658431c8f0180e914633d477ae66de",
    "remote_checksum": "443b9bc56465af898faf3feca6938962daf4c2aa",
    "remote_md5sum": null
}
subido por server-nextcloud1
iguales
```

- La subida la atiende `server-nextcloud1` y responde `201` (creado; `204` si el fichero ya existía).
- La descarga la atiende `server-nextcloud2` y devuelve el mismo contenido.
- El fichero está en `/srv/nextcloud` de `server-db-nextcloud`, el directorio que montan por NFS los dos servidores, y es idéntico al que se subió.
