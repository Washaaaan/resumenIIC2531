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
    margin-top:0px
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

# Separación de Privilegios en OpenSSH

Cómo limitar el daño de bugs inevitables aislando el código expuesto del código con autoridad.

---

# Bugs inevitables: Plan A y Plan B

* El software es complejo, así que siempre aparecen bugs y exploits.
* **Plan A:** encontrarlos, arreglarlos y evitar crear nuevos.
  * Hay mucho progreso, pero no basta para sistemas grandes.
* **Plan B:** construir sistemas seguros incluso con bugs.
* Meta: aplicar el **principio de mínimo privilegio**.
  * Cada componente debe tener solo los privilegios necesarios para su trabajo.
* No se evita el bug: se reduce lo que el atacante obtiene al explotarlo.

---

# SSH y OpenSSH

* **SSH (Secure Shell)** es un protocolo para sesiones remotas y comandos sobre una red no confiable.
  * Modelo cliente-servidor.
  * Canal cifrado y autenticado.
* Usos: administración remota, transferencia de archivos y túneles.
* **SSH es el protocolo**, no una implementación concreta.
* **OpenSSH** es una implementación de código abierto originada en OpenBSD.
  * Incluye `ssh`, `sshd`, `scp`, `sftp` y `ssh-keygen`.
* Aquí estudiamos su diseño de separación de privilegios.

---

# OpenSSH antes de privsep

* Un **listener de larga vida** corre como root, hace `bind` al puerto 22 y acepta conexiones.
* Por cada conexión, hace `fork` de un **hijo privilegiado**.
* Ese hijo sigue como root y maneja toda la conexión:
  * protocolo y mensajes de red no confiables;
  * autenticación;
  * creación y mantenimiento de la sesión.

**Riesgo:** un bug remoto en el hijo por conexión expone directamente privilegios de root.


---

# Superficie expuesta y daño de los bugs

* **Código ejecutado por el hijo root:** compresión con zlib, parsing de paquetes, cifrado e intercambio de llaves.
* También autenticación (contraseñas, llaves públicas, challenge-response), creación de sesión y re-negociación de llaves.
* Un buffer overflow puede ejecutar código arbitrario.
* También puede filtrar memoria sensible, como la llave privada.
* O acceder a archivos incorrectos con privilegios de root.
* El diseño de “cáscara dura, interior blando” hace que un solo bug comprometa todo.

**El daño no depende solo de la gravedad del bug, sino de cuánto privilegio alcanza.**

---

# Gran idea: separación de privilegios

* Dividir el software y los datos para limitar el daño de los bugs.
* **Mínimo privilegio:** cada parte conserva solo la autoridad que necesita.
* **Menor superficie de ataque:** el atacante alcanza menos código privilegiado.
* Es una defensa de arquitectura, no un parche puntual.
* Funciona incluso si el código expuesto sigue teniendo vulnerabilidades.

**No evita el bug: reduce el impacto de explotarlo.**

---

# La separación de privilegios es difícil

* Hay que diseñar un plan de separación fructífero.
* Hay que aislar: procesos, VMs, contenedores, SFI u otros dominios.
* Hay que permitir interacción controlada mediante una API estrecha.
* Hay que mantener buen rendimiento, con pocos cruces en la ruta crítica.
* Hay que refactorizar el software existente para respetar la frontera.

**Criterios posibles:** por servicio o dato, por usuario, por propensión a bugs, por exposición a red o por privilegio inherente.

---

# OpenSSH con separación de privilegios

* El **listener privilegiado** acepta la conexión y hace `fork` de un **monitor privilegiado por conexión**.
* El monitor hace `fork` de un **worker pre-auth no privilegiado**, que hereda la conexión TCP.
* El worker procesa paquetes, criptografía, intercambio de llaves y compresión.
* El worker pide por IPC solo las operaciones sensibles que expone el monitor.
* Tras autenticar, el worker pre-auth exporta estado y termina.
* El monitor crea un **worker post-auth** con el UID/GID del usuario.
* Finalmente se crea la shell; el worker continúa manejando el canal cifrado.


---

# ¿Qué queda detrás de la frontera privilegiada?

**Capacidades que históricamente requieren root:**

* Leer la llave privada del host protegida por permisos del sistema.
* Crear y limpiar pseudo-terminales (PTY).
* Crear un proceso con el UID/GID del usuario autenticado.

**Decisiones confiables u operaciones con secretos:**

* Verificar contraseñas contra el backend protegido.
* Decidir si una cuenta o llave pública está autorizada y validar la prueba.
* Firmar el intercambio de llaves sin revelar la llave privada del host.

No toda decisión de autenticación es un syscall exclusivo de root, pero su resultado es de seguridad y debe quedar fuera del worker comprometible.

---

# API del monitor: operaciones y autenticación

* La separación introduce una **API IPC explícita** entre worker y monitor.
* Mensajes estructurados: tipo de solicitud, longitud y argumentos serializados.
* Lista cerrada de operaciones; el monitor valida solicitud, **estado del protocolo**, orden y frecuencia.
* El worker recibe un resultado o recurso acotado, nunca la llave privada ni la base de autenticación.
* **Contraseña:** el monitor consulta el backend y devuelve sí/no.
* **Llave pública:** primero autoriza la llave, luego verifica la firma sobre los datos correctos.
* **Challenge-response:** el monitor genera el challenge y valida la respuesta.

El código relevante vive en `monitor.h`, `monitor.c` y `monitor_wrap.c`.

---

# Secuencia de una conexión: dos workers

* El listener acepta y crea el monitor privilegiado.
* El monitor crea el worker pre-auth sin privilegios.
* El worker negocia y autentica mediante la API del monitor.
* Al autenticar, el worker exporta el estado y termina.
* El monitor crea el worker post-auth con el UID del usuario.
* El nuevo worker reconstruye la sesión y atiende la shell.


---

# Validación, operaciones limitadas y superficies

* Una API pequeña no basta: el monitor controla orden, contexto y frecuencia.
* Estados: **conexión nueva → usuario identificado → autenticado**.
* **Solo una vez:** firmar el intercambio con la llave del host (`MON_ONCE`).
* **Solo en autenticación:** verificar una credencial (`MON_AUTH`); fuera de estado, rechazar o terminar.
* Un worker comprometido no obtiene la llave privada: pide una firma ligada a la conexión.
* Tampoco enumera usuarios ni lee la base: consulta un nombre o verifica una credencial concreta.
* **Worker:** recibe red arbitraria y concentra el código propenso a bugs; es un dominio sacrificable. **Monitor:** recibe IPC estructurada y es código crítico.


---

# Daño de un worker comprometido

* **Pre-autenticación:**
  * Puede probar credenciales mediante el monitor, pero no saltarse la autenticación.
  * Puede obtener una única firma de la llave del servidor (`MON_ONCE`), no la llave privada.
  * Esa firma solo sirve para una conexión simultánea coordinada, no para sesiones posteriores.
* **Post-autenticación:**
  * Actúa con permisos del usuario autenticado, no como root.
  * Puede abusar de recursos de ese usuario o de conexiones salientes.
  * Puede agotar CPU, memoria, procesos o conexiones; privsep no impone todas las cuotas.

**El impacto queda acotado, pero no desaparece.**

---

# Mecanismos de aislamiento y control

* **Procesos Unix** como dominios de protección.
* **UIDs y permisos de archivos** para separar identidades.
* **`setuid(uid)`:** un proceso root abandona privilegios.
  * El drop debe limpiar IDs real, efectivo y guardado, y grupos suplementarios.
  * Cambiar solo el UID efectivo puede ser reversible.
* **`chroot(dirname)`:** restringe la vista del filesystem del worker pre-auth.
  * Reduce rutas nombrables, pero conserva syscalls, fds heredados y red.
* **`P_SUGID`:** impide que un proceso haga `ptrace` sobre otro, incluso con el mismo UID.
* **Paso de file descriptors:** el monitor crea un recurso y entrega el fd concreto.

---

# FD passing y transferencia de estado

* Un proceso privilegiado abre o crea un recurso y pasa su **file descriptor** por un socket Unix.
* Ejemplo: el monitor crea un pseudo-terminal y entrega el fd al worker.
* El worker usa ese recurso concreto sin obtener la capacidad general de crear otros.
* El fd funciona como una **capacidad acotada** por el objeto y sus permisos.

**Tras autenticar no se puede pasar el UID como fd:**

* OpenSSH mata el worker pre-auth y crea uno nuevo post-auth.
* Debe transferir algoritmos y llaves, contadores de secuencia, datos en buffer y estado de compresión.
* Perder un contador o buffer rompe el protocolo: el nuevo worker debe continuar exactamente la misma sesión.

---

# zlib, memoria compartida y refactorización

**Problema con zlib:** asignaba sus propios buffers, que debían sobrevivir al cambio de worker.

* Solución histórica: `malloc/free` especial que asigna en **memoria compartida**.
* Ventaja: transparente para código existente como zlib.
* Desventajas: interfaz compleja con el monitor y riesgo de punteros corruptos.
* La compresión pre-auth era indeseable por razones criptográficas.
* El mecanismo se eliminó en 2016 al dejar de comprimir en el proceso pre-auth.

**Refactorización:** `authok = PRIVSEP(auth_password(...))` conserva la llamada lógica.
* Sin privsep ejecuta la función local; con privsep serializa la solicitud al monitor.
* El handler privilegiado queda tras una interfaz auditable.

---

# Evaluación: debilidades y rendimiento

* **Worker:** bugs remotos aún permiten control del proceso, DoS y abuso de la API.
* **Monitor:** el parser IPC, la máquina de estados y las decisiones de autenticación son críticos.
* **Listener:** conserva root y acepta conexiones, aunque ejecuta menos protocolo.
* **Kernel:** un exploit local podría escapar del aislamiento y obtener root.

**Cifras del paper (2003):**

* 67,70% del código sin privilegios; 32,30% con privilegios.
* El monitor son ~900 LOC, 3,46% del total.
* Solo código propio de OpenSSH: aproximadamente 75% / 25%.
* Vulnerabilidades históricas pre y post-auth habrían quedado contenidas.
* Rendimiento: prácticamente sin overhead, porque el monitor no está en la ruta crítica de datos.

---

# OpenSSH hoy y conclusiones

* **9.8 (2024):** `sshd-session` por conexión; `sshd` queda como listener mínimo.
* **10.0 (2025):** `sshd-auth` separa la autenticación de usuario del resto de la conexión.
* Tras autenticar, el código de `sshd-auth` ya no está en el proceso que continúa la sesión.

**Por qué funciona bien para OpenSSH:**

* Cada conexión es mayormente independiente.
* Hay pocos recursos privilegiados durables.
* La transferencia de datos post-login no cruza el monitor por cada paquete.

**Resumen:** privsep limita el impacto de bugs, no los evita. La API IPC y su máquina de estados hacen significativa la frontera. El TCB restante incluye listener, monitor, kernel y la validación de la interfaz.

---

# Pregunta 1

¿Qué significa “construir sistemas seguros incluso con bugs” y cómo se relaciona con el mínimo privilegio?

**Respuesta:**

* Asume que el software complejo siempre tendrá vulnerabilidades explotables.
* En vez de confiar solo en arreglar bugs, reduce lo que un exploit puede alcanzar.
* Cada componente conserva únicamente los privilegios necesarios para su función.
* La separación de privilegios limita el daño aunque el bug siga presente.

---

# Pregunta 2

En la arquitectura antigua de OpenSSH, ¿por qué un bug remoto era especialmente grave?

**Respuesta:**

* El listener hacía `fork` de un hijo que seguía ejecutándose como root.
* Ese hijo procesaba directamente mensajes de red no confiables.
* También manejaba autenticación, criptografía, compresión y creación de sesión.
* Un fallo de memoria o de parsing podía exponer privilegios de root o la llave privada.

---

# Pregunta 3

¿Cómo hace OpenSSH para que el worker comprometido no obtenga la llave privada del host ni la base de autenticación?

**Respuesta:**

* El worker no accede directamente a los recursos privilegiados.
* Envía solicitudes IPC estructuradas a un monitor que sigue como root.
* El monitor valida tipo, argumentos, fase y frecuencia, y devuelve resultados acotados.
* Para firmar, entrega una firma ligada a la conexión; para autenticar, solo un sí/no.

---

# Pregunta 4

¿Qué estado debe transferirse al crear el worker post-autenticación y por qué es delicado?

**Respuesta:**

* Algoritmos y llaves de cifrado y autenticación.
* Contadores de secuencia de los mensajes de red.
* Datos ya recibidos que siguen en buffer.
* Estado de compresión del stream, cuando existía; perder cualquiera rompe el protocolo.
