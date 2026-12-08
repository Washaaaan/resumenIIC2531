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
    margin-left: 400px;
  }

  img[alt~="align-center"] {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
  }
  
  /* Right-align terminal commands */
  .terminal-commands {
    text-align: right;
    margin-left: 400px;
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
  
  /* Alternative: Use opacity for a more subtle effect */
  ul ul, ol ol {
    opacity: 0.8;
  }

---

# Firecracker: aislamiento de SO y VM

### IIC2531 — Clase 04

MicroVMs para ejecutar código arbitrario con bajo overhead.

---

# AWS Lambda y el desafío

- **FaaS:** el cliente entrega una función; AWS administra los servidores.
- Se configura runtime, memoria y eventos; se paga por invocación y tiempo.
- AWS inicia instancias al llegar solicitudes y escala según la carga.
- **Seguridad:** código arbitrario debe aislarse de otros clientes.
- **Rendimiento:** la carga varía; puede ser mucho menor que una máquina.
- **Meta:** dominios de aislamiento fuertes con bajo overhead.

---

# Aislamiento con procesos Linux

- IDs de usuario y permisos por archivo.
- Diseñado para compartir de forma granular entre usuarios, no para aislamiento grueso.
- Demasiados recursos compartidos: filesystem, red, PIDs.
- `chroot` y permisos ayudan, pero no bastan.
- Un proceso comprometido puede afectar a sus vecinos.

**La separación por procesos funciona, pero exige coordinar muchas dimensiones a mano.**

---

# Aislamiento con contenedores Linux

- Empaquetan software y dependencias, y aíslan su ejecución.
- Los procesos siguen compartiendo el kernel y sus recursos.
- **Namespaces:** restringen qué puede ver y nombrar cada proceso.
  - Filesystem, PIDs, red, usuarios, IPC.
- **Mount namespace + `pivot_root`/`chroot`:** aíslan el filesystem.
- **cgroups:** limitan CPU, memoria e I/O; frenan DoS, pero no son un límite de seguridad.
- Un runtime combina las técnicas y ejecuta el proceso dentro del entorno.

---

# ¿Por qué los namespaces no bastan para Lambda?

- El kernel Linux es compartido por todos los contenedores.
- Superficie amplia: cientos de syscalls y muchas operaciones `ioctl`.
- Gran cantidad de código en C, con buffer overflows y use-after-free.
- No hay aislamiento dentro del kernel mismo.
- Un error del kernel permite **escalación local de privilegios** y escapar.
- Se descubren nuevos errores LPE cada año.

**Compartir kernel implica que un fallo del kernel puede romper todos los límites.**

---

# seccomp-bpf y sus límites

- El kernel ejecuta un programa BPF antes de procesar cada syscall.
- El filtro examina número y argumentos; los hijos heredan el filtro.
- Reduce la superficie bloqueando syscalls innecesarias o sospechosas.
- **Problema:** bloquear syscalls poco comunes rompe código legítimo del cliente.
- Permitir las comunes todavía expone una parte importante del kernel.
- No corrige errores del propio kernel.

---

# VMs: frontera más fuerte, costo más alto

- Ejecutar Linux en una VM invitada con su propio kernel.
- Superficie menor: instrucciones de CPU y dispositivos virtuales, no syscalls complejas.
- Históricamente, menos escapes que un kernel compartido.
- **Costo:** arranque lento y mucha memoria por VM.
- **Riesgo:** errores en el VMM; QEMU tiene ~1.4M líneas de C.
- Plan del paper: un VMM nuevo y mínimo, manteniendo KVM.

---

# Contenedores vs. VMs

<style scoped>
section { align-items: stretch; }
img { display: block; margin: 10px auto 0; }
</style>

![w:1000](../assets/clase04/containers-vs-vms.svg)

---

# KVM y QEMU

- **KVM:** subsistema del kernel para virtualización asistida por hardware.
  - Expone `/dev/kvm`; un VMM en user space lo utiliza.
  - Gestiona vCPUs, memoria invitada y ejecución virtualizada.
  - No implementa una VM completa: faltan dispositivos y arranque.
- **QEMU:** implementa dispositivos reales y virtuales (`virtio`).
  - Emulación por software (TCG) o virtualización por hardware (KVM).
  - Carga firmware (SeaBIOS/OVMF) o un kernel directamente.

---

# Diseño de Firecracker: un VMM mínimo

- Usa **KVM** para CPU virtual y memoria.
- Implementa un VMM especializado en lugar de QEMU.
- Solo un conjunto mínimo de dispositivos:
  - `virtio` network, `virtio` block, teclado y puerto serie.
- Prefiere **dispositivos de bloque** en vez de un filesystem.
  - El filesystem tiene estado y operaciones complejas.
  - El bloque es simple: bloques de 4 KB numerados, leer/escribir y flush.

**Menos código y menos interfaz significan menos superficie de ataque.**

---

# Sin emulador general y sin BIOS

- No incluye un emulador general de CPU.
  - Las instrucciones del invitado se ejecutan directamente con KVM.
  - Las operaciones sensibles producen *VM exits* manejados por KVM o el VMM.
- No soporta BIOS.
  - Solo carga el kernel en la VM al inicializar y comienza a ejecutarlo.
- Arranque más corto y menos componentes que virtualizar.
- El modelo de dispositivos queda acotado a lo que la carga realmente necesita.

---

# La pila de Firecracker

<style scoped>
section { align-items: stretch; }
img { display: block; margin: 6px auto 0; }
</style>

![w:920](../assets/clase04/firecracker-stack.svg)

---

# Implementación en Rust

- Lenguaje **memory-safe**, salvo bloques explícitos `unsafe`.
- Al momento del paper: ~50K líneas, mucho menos que QEMU.
- Hace improbable un buffer overflow en el VMM.
- El compilador y el modelo de ownership eliminan clases de errores.
- Rust no elimina errores lógicos, de protocolo ni de gestión de recursos.
- El código pequeño facilita auditar la frontera de confianza.

---

# El jailer: aislar al propio VMM

- Programa separado que configura el aislamiento antes de ejecutar el VMM.
- Crea un mount namespace y usa `pivot_root`/`chroot` para restringir el filesystem.
- Ejecuta el VMM con un usuario y grupo sin privilegios.
- Puede configurar cgroups y límites de recursos.
- Los namespaces de red y PID son opcionales.
- Firecracker instala filtros seccomp-bpf sobre las syscalls permitidas.
- **Defensa en profundidad:** si se explota el VMM, escalar sigue siendo difícil.

---

# Defensa en profundidad del jailer

<style scoped>
section { align-items: stretch; }
img { display: block; margin: 6px auto 0; }
</style>

![w:900](../assets/clase04/jailer-defense-in-depth.svg)

---

# Arquitectura de Lambda

- Muchos **workers**: máquinas físicas ejecutando MicroVMs de Firecracker.
- Cada worker tiene un número fijo de **slots** disponibles.
- El código del cliente ocupa un slot: se inicia la VM y se carga el código.
- El **manager de workers** decide dónde enrutar las solicitudes.
- El **frontend** consulta al manager y envía la solicitud directamente al worker.
- Cada invocación queda dentro de una MicroVM con su propio kernel.

---

# La arquitectura en una imagen

<style scoped>
section { align-items: stretch; }
img { display: block; margin: 6px auto 0; }
</style>

![w:980](../assets/clase04/lambda-firecracker-architecture.svg)

---

# Evaluación: rendimiento, seguridad y límites

- **Overhead bajo:** ~3 MB por VM inactiva y ~125 ms de arranque.
- Rendimiento de CPU cercano a KVM.
- I/O limitado en la versión evaluada: disco y red requerían optimizaciones.
- **Seguridad:** Rust, VMM pequeño y capas del jailer reducen la superficie.
- **TCB:** KVM y el kernel del host siguen fuera del aislamiento de Firecracker.
- Evolución: soporte aarch64, más dispositivos y ~120K líneas frente a 2.4M de QEMU.
- Errores lógicos persisten (vsock, virtio-net, consola): Rust no lo garantiza todo.

---

# Pregunta de prueba 1

**¿Por qué AWS Lambda no puede apoyarse solo en contenedores?**

**Respuesta:**
- Todos los contenedores comparten el kernel del host.
- Un error LPE del kernel permitiría escapar del aislamiento.
- La superficie incluye cientos de syscalls e `ioctl`.
- Se necesita una frontera más fuerte para código arbitrario de clientes.

---

# Pregunta de prueba 2

**¿Qué aporta KVM y qué queda a cargo del VMM?**

**Respuesta:**
- KVM virtualiza CPU y memoria con asistencia de hardware.
- Expone `/dev/kvm` y gestiona vCPUs y memoria invitada.
- No implementa dispositivos, arranque ni administración de la VM.
- Firecracker aporta el modelo mínimo de dispositivos y el arranque del kernel.

---

# Pregunta de prueba 3

**¿Por qué Firecracker prefiere dispositivos de bloque a un filesystem?**

**Respuesta:**
- Un filesystem tiene estado complejo: directorios, enlaces, tamaños variables.
- Sus operaciones son numerosas: crear, borrar, renombrar, append.
- El dispositivo de bloque solo maneja bloques de 4 KB numerados.
- Menos operaciones implican menos superficie y un límite más simple.

---

# Pregunta de prueba 4

**¿Qué protege el jailer y qué queda fuera de su alcance?**

**Respuesta:**
- Restringe filesystem, usuario, recursos, red/PID opcionales y syscalls.
- Agrega capas si el proceso VMM es comprometido.
- No protege de una vulnerabilidad en KVM o en el kernel del host.
- KVM y el kernel anfitrión siguen siendo parte de la base de confianza.
