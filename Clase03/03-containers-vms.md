---
marp: true
theme: default
paginate: true
backgroundColor: #fff
backgroundImage: url('../assets/hero-background.svg')
style: |
  section {
    font-size: 28px;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    align-items: flex-start;
    padding-top: 50px;
  }

  img[alt~="align-right"] {
    position: absolute;
    margin-top: 0px;
  }

  img[alt~="align-center"] {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
  }

  /* Make sub-bullets lighter and smaller */
  ul ul li, ol ol li {
    color: #666666;
    font-size: 0.9em;
  }

  /* Make nested sub-bullets even lighter, italic, and smaller */
  ul ul ul li, ol ol ol li {
    color: #666666;
    font-style: italic;
    font-size: 0.8em;
  }

  ul ul, ol ol {
    opacity: 0.8;
  }

---

# Linux Containers y Máquinas Virtuales

### IIC2531 — Clase 03

De separar procesos a construir límites operacionales.

---

# El problema: compartir un host sin compartir el destino

- Una aplicación web, una base de datos y workers conviven en el mismo servidor.
- Si la web es comprometida, ¿puede leer los datos de la base?
- Si un proceso agota la memoria, ¿sobrevive el resto?
- ¿Cómo desplegamos servicios con dependencias incompatibles?
- ¿Qué debemos capturar para reproducir el sistema mañana?

**Objetivo:** reducir cuánto puede **ver, usar y hacer** cada componente.

---

# Dos modelos de aislamiento

- **Máquina virtual:** la máquina física ejecuta varios kernels.
  - Cada VM incluye su propio sistema operativo invitado.
  - Un hipervisor media el acceso al hardware.
- **Contenedor:** un kernel ejecuta varios espacios de usuario aislados.
  - Los procesos siguen siendo procesos del host.
  - El kernel aplica aislamiento y límites.

> VM: **muchos kernels**. Contenedor: **un kernel, muchas vistas**.

---

# Muchos kernels vs. muchas vistas

<style scoped>
section { align-items: stretch; }
img { display: block; margin: 4px auto 0; }
</style>

![w:1050](../assets/clase03/vm-vs-container-kernels.svg)

---

# Del kernel a la máquina virtual

- El **kernel** administra procesos, memoria, dispositivos, red, permisos y syscalls.
- Las aplicaciones no tocan el hardware: le piden servicios al kernel.
- Una **VM** es una computadora implementada en software.
- El **hipervisor** o VMM presenta vCPU, memoria y dispositivos virtuales.
- Sobre ese hardware arranca un sistema operativo con su propio kernel invitado.

**Consecuencia:** el kernel compartido hace livianos a los contenedores, pero también es parte de su frontera de seguridad.

---

# ¿Cómo se ejecuta una máquina virtual?

<style scoped>
section { align-items: stretch; }
img { display: block; margin: 6px auto 0; }
</style>

![w:940](../assets/clase03/vm-execution-stack.svg)

---

# chroot: una primera aproximación

- `chroot` cambia el directorio raíz que ve un proceso.
- Controla la **vista del filesystem**: por ejemplo, `/` pasa a ser `/home/ignacio`.
- No aísla procesos, red, recursos ni privilegios por sí solo.
- Un proceso suficientemente privilegiado puede escapar.

**Lección:** cambiar `/` resuelve una dimensión; un contenedor necesita varias capas coordinadas.

---

# Entonces, ¿qué es un contenedor?

- No es una “mini VM”: es un **grupo de procesos** del host.
- El runtime configura para ellos:
  - **namespaces** para vistas privadas;
  - **cgroups** para contabilizar y limitar recursos;
  - **capabilities** para dividir el poder de `root`;
  - **seccomp-bpf** para filtrar syscalls;
  - un filesystem raíz y una configuración de ejecución.

Arranca en milisegundos o segundos y tiene menos overhead que una VM.

**Es el resultado de componer mecanismos, no un único mecanismo del kernel.**

---

# Namespaces: ¿qué puede ver el proceso?

- Entregan a un grupo de procesos una **vista aislada** de un recurso global.
- No son una autorización universal: controlan qué aparece en esa vista.
- **Analogía:** habitaciones separadas en una casa.
  - Cada habitación ve sus propios objetos.
  - La infraestructura de la casa sigue siendo compartida.
- Linux moderno ofrece ocho tipos principales.

**Los namespaces responden “¿qué ve?”, no “¿cuánto puede usar?”.**

---

# Tipos de namespaces

- **PID y UTS:** procesos, identificadores, hostname y dominio.
- **cgroup:** vista de la jerarquía de cgroups.
- **IPC:** semáforos, colas de mensajes y memoria compartida.
- **User:** IDs de usuarios y privilegios.
- **Mount:** árbol de puntos de montaje.
- **Network:** interfaces, rutas, puertos y firewall.
- **Time:** offsets de algunos relojes del sistema.

---

# PID y Network en la práctica

- **PID:** cada contenedor ve sus procesos desde PID 1.
  - En el host, `nginx` es PID 1234; dentro del contenedor es PID 1.
  - El host sí puede observar ambos contenedores.
- **Network:** cada contenedor tiene su propia pila de red.
  - Interfaces, IPs, rutas, puertos y reglas de firewall.
  - Dos contenedores pueden escuchar en el puerto 80 sin conflicto.
  - El runtime los conecta con `veth` y un bridge.

---

# Mount, User e IPC

- **Mount:** cada contenedor ve su propio árbol de montajes como `/`.
  - Puede implementarse con un directorio, volúmenes o capas de filesystem.
  - En LXC, el host lo expone como `/var/lib/lxc/mi-contenedor/rootfs`.
- **User:** mapea UIDs/GIDs internos a IDs distintos en el host.
  - `root` (UID 0) puede mapearse a 100000 fuera del namespace.
  - Mejora la frontera, pero no elimina fallas del kernel ni malas configuraciones.
- **IPC:** aísla semáforos, colas y memoria compartida; no cruzan namespaces por defecto.

---

# Control Groups: ¿cuánto puede usar?

- Contabilizan y limitan recursos de un grupo de procesos.
- **Problema:** un servicio sin límites degrada a todos sus vecinos.
- Funciones principales:
  - **límites:** máximos de memoria, CPU o I/O;
  - **contabilidad:** observación del consumo;
  - **priorización:** reparto relativo de recursos;
  - **control:** congelar o gestionar grupos.

Los namespaces no impiden que un proceso consuma todo el host; los cgroups sí acotan ese impacto.

---

# cgroups v2 en la práctica

<style scoped>
pre { font-size: 21px; }
</style>

```ini
lxc.cgroup2.memory.max = 2G
lxc.cgroup2.cpu.max = 50000 100000
lxc.cgroup2.cpuset.cpus = 0-1
lxc.cgroup2.io.max = 8:0 rbps=10485760
```

- **Memoria:** al llegar a 2 GB se activa reclaim y eventualmente el OOM killer del cgroup.
- **CPU:** `50000 100000` permite 50% de un núcleo; `cpuset` fija núcleos concretos.
- **I/O:** limita a 10 MB/s la lectura en el dispositivo `8:0`.
- Evita que una base de datos o un servicio monopolice CPU, memoria o disco.

---

# Capabilities: dividir el poder de root

- El modelo tradicional es casi binario: `root` puede casi todo; un usuario normal, poco.
- Muchas aplicaciones solo necesitan **una** operación privilegiada.
  - Ejemplo: crear sockets RAW para `ping`.
- Regalar todo `root` viola el mínimo privilegio.
- Linux divide el privilegio en unidades independientes:
  - `CAP_CHOWN`, `CAP_NET_ADMIN`, `CAP_NET_RAW`, `CAP_SYS_TIME`, `CAP_KILL`.
- Se conservan solo las necesarias y se elimina el resto.

**Una capability es una unidad de privilegio, no una identidad de usuario.**

---

# Capabilities en la práctica

<style scoped>
pre { width: 85%; margin-left: 0; font-size: 22px; }
</style>

```
$ getcap /bin/ping
/bin/ping = cap_net_raw+ep
$ cp /bin/ping .
$ ./ping google.com
ping: socket: Operation not permitted
$ sudo setcap cap_net_raw=ep ./ping
```

- En `cap_net_raw+ep`, la capability queda **permitted** y **effective**.
- `cp` normal no preserva atributos extendidos: la copia pierde la capability.
- `setcap` devuelve solo ese privilegio, sin setuid root.
- En contenedores se parte eliminando capabilities innecesarias.

---

# Seccomp-bpf: reducir la interfaz con el kernel

- **Seccomp:** *Secure Computing Mode*.
- **BPF:** mecanismo del kernel para evaluar filtros.
- Permite, niega o registra syscalls según una política.
- Linux expone cientos de syscalls; una aplicación necesita un subconjunto.
- Docker niega por defecto operaciones como `reboot`, `swapon`, `mount`, `kexec_load` y ciertos usos de `ptrace`.
- En LXC se configura con `lxc.seccomp.profile = /ruta/perfil`.
- Estrategias: **allowlist** (solo lo necesario) o **denylist** (lo conocido como peligroso).

**Reduce la superficie de ataque; no reemplaza namespaces, capabilities ni parches.**

---

# Todo junto, y los límites de la frontera

- **Namespaces — visibilidad:** no ve procesos, red ni montajes ajenos.
- **cgroups — consumo:** no supera políticas de memoria, CPU o I/O.
- **Capabilities — privilegios:** `root` no conserva todo su poder.
- **seccomp-bpf — interfaz:** no invoca syscalls fuera de la política.
- **Límite:** los contenedores comparten kernel; una vulnerabilidad puede atravesarlos.
- Montajes privilegiados, sockets del host o capabilities amplias abren la frontera.
- Para distinta confianza, una **VM** ofrece un límite más fuerte; es común correr contenedores dentro de VMs.

**Aislamiento es una propiedad del diseño y la configuración, no una etiqueta.**

---

# Pregunta de prueba 1

**¿Por qué un contenedor no es simplemente una máquina virtual pequeña?**

**Respuesta:**
- Un contenedor es un grupo de procesos del host, no una máquina con kernel propio.
- Comparte el kernel con el host y con otros contenedores.
- Su aislamiento surge de namespaces, cgroups, capabilities y seccomp.
- Una VM virtualiza hardware y ejecuta un kernel invitado independiente.

---

# Pregunta de prueba 2

**¿Qué dimensión resuelve cada mecanismo de Linux?**

**Respuesta:**
- **Namespaces:** qué puede ver y nombrar el proceso.
- **cgroups:** cuánto CPU, memoria e I/O puede consumir.
- **Capabilities:** qué operaciones privilegiadas puede ejecutar.
- **seccomp-bpf:** qué syscalls puede invocar.

---

# Pregunta de prueba 3

**¿Por qué `chroot` o un user namespace no bastan por sí solos?**

**Respuesta:**
- `chroot` solo cambia la vista del filesystem.
- No aísla procesos, red, recursos ni privilegios.
- Un proceso privilegiado puede escapar del nuevo raíz.
- El user namespace mejora la frontera, pero el kernel compartido sigue siendo atacable.

---

# Pregunta de prueba 4

**¿Cuándo conviene una VM en lugar de un contenedor?**

**Respuesta:**
- Cuando se requiere un kernel u sistema operativo distinto.
- Cuando la carga no es confiable y no se acepta compartir kernel.
- Cuando se necesita una frontera más fuerte ante fallas del kernel invitado.
- El costo es mayor arranque, más memoria y menor densidad; ambos modelos pueden combinarse.
