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

# Separación de privilegios

### IIC2531 — Clase 02

OKWS: cómo construir un servidor seguro **aunque** haya bugs.

---

# El problema: ¿qué hacer con los bugs?

- **Plan A:** encontrarlos, corregirlos y evitar crear nuevos.
- Ha habido gran progreso: *buffer overflows*, mitigaciones, herramientas.
- Pero la historia sugiere que seguiremos inventando bugs.
- Un solo fallo puede exponer todo el sistema.
- Pregunta clave: ¿podemos diseñar para que un bug **no sea devastador**?

---

# Configuración tradicional: Apache monolítico

- N procesos idénticos atienden solicitudes HTTP.
- Cada proceso contiene **todo** el código de aplicación.
- Atiende a muchos usuarios y muchos tipos de operación.
- Una única base de datos guarda claves, cookies, mensajes, perfiles.
- Es conveniente y eficiente, pero segura solo si el código no tiene bugs.
- Una inyección o un *buffer overflow* expone toda la base de datos.

---

# "Cáscara dura, interior blando"

- *Buffer overflow* + inyección de código puede entregar la DB completa.
- Bugs de memoria permiten leer datos de la aplicación.
- Faltan verificaciones de control de acceso antes de consultar.
- Path traversal: `open("/profiles/" + user)` con `user = ../etc/passwd`.
- Inyección SQL: `"SELECT email FROM users WHERE id = " + userid`.
- El perímetro parece sólido, pero cada componente interno es blando.
- Por eso los bugs se vuelven **devastadores**.

---

# Plan B: separación de privilegios

- Dividir software y datos para limitar el daño de los bugs.
- **Mínimo privilegio:** un exploit exitoso obtiene poco.
- **Superficie de ataque:** el atacante alcanza menos código con bugs.
- No elimina los errores; cambia su impacto máximo.
- Asume que algunos componentes **serán** comprometidos.
- Es una idea poderosa contra software defectuoso o malicioso.

---

# Elegir el esquema de separación

- Por **servicio o tipo de dato**: perfiles vs contraseñas.
- Por **usuario**: mi correo vs tu correo.
- Por **cantidad de bugs**: decodificar imágenes vs todo lo demás.
- Por **exposición directa**: parsing HTTP vs lógica interna.
- Por **privilegio inherente**: ocultar superusuario y la base de datos.
- La partición es una decisión de diseño, no un detalle de implementación.

---

# Por qué es difícil

- Hay que **aislar** componentes: procesos, contenedores, VMs.
- Hay que permitir **interacción controlada** entre ellos.
- Hay que conservar **rendimiento** y funcionalidad.
- Partición demasiado fina: complejidad y costo.
- Partición demasiado gruesa: el daño vuelve a ser total.
- OKWS es un caso de estudio de cómo resolver ese equilibrio.

---

# Principios de OKWS

- Partimos de una aplicación monolítica que hay que separar.
- Los procesos deben correr ***chrooted***.
- Los procesos deben correr como **usuarios no privilegiados**.
- Los procesos deben tener **privilegios mínimos de base de datos**.
- Funcionalidad independiente debe estar en **procesos independientes**.
- Juntos convierten un fallo local en un daño acotado.

---

# Partición del servidor

- **okld** (*OK Launcher Daemon*): lanza servicios según un archivo de configuración.
- **okd** (*OK Dispatcher*): enruta cada request al servicio correspondiente.
- **pubd**: acceso controlado a archivos y plantillas.
- **oklogd** (*OK Logger Daemon*): escribe los logs.
- **dbproxy**: intermediario entre servicios y base de datos.
- **servicios**: lógica de la aplicación, uno por funcionalidad.
- Todo servicio corre en *chroot*, con UID propio, y habla con la DB por RPC.

![width:560px align-center](../assets/clase02/OK_arch.png)

---

# Servicios de aplicación

- Servicios específicos del dominio: *matching*, mensajería, perfil, fotos.
- El inicio de sesión probablemente también es un servicio aparte.
- Cada servicio solo ve los datos que necesita.
- Un servicio pequeño puede tener pocos bugs; uno sensible debería ser pequeño.
- La granularidad sigue el **tipo de dato y el riesgo**, no la conveniencia.
- Los servicios no acceden directamente a archivos ni a la DB.

---

# Por qué esta separación

- La mayoría de los bugs están en el código de servicio.
- Esos servicios son complejos y los escriben expertos del dominio, no de seguridad.
- Idealmente, personal de seguridad escribe okld, okd y dbproxy.
- `dbproxy` restringe qué consultas puede hacer cada servicio.
- Un *buffer overflow* en el editor de perfil no expone las contraseñas.
- Puede comprometer los perfiles, pero no **todo** el sistema.
- Un componente comprometido no debe ganar todos los privilegios.

---

# Daño = privilegio: componentes de control

- **okld:** privilegios de superusuario en la máquina; superficie pequeña.
- **okd:** puede interceptar todo el HTTP y robar credenciales.
- Su superficie es el parsing de la primera línea de la solicitud.
- **pubd:** acceso parcial al sistema de archivos; podría corromper plantillas.
- **oklogd:** puede alterar o borrar logs y cubrir huellas.
- Cada componente se juzga por **qué puede hacer si cae**, no por su tamaño.

---

# Daño = privilegio: datos y servicios

- **servicio:** accede a los datos de su función para cualquier usuario.
- Su superficie incluye HTTP y, peligrosamente, **contenido de la DB**.
- **dbproxy:** puede leer o cambiar todos los datos de su base.
- Su superficie son las RPC de servicios autorizados y no autorizados.
- `dbproxy` es la pieza más poderosa: debe ser pequeña y muy revisada.
- El diseño busca que ningún compromiso aislado otorgue control total.

---

# dbproxy y autenticación entre servicios

- La DB acepta SQL general: puede leer y modificar cualquier cosa.
- `dbproxy` acepta **RPC, no SQL**, y genera las consultas él mismo.
- Así el código del servicio no queda expuesto a inyección SQL.
- `dbproxy` conoce la **matriz servicio/consulta**: allí vive la política.
- Cada servicio tiene un token secreto de 20 bytes, entregado por `okld`.
- El servicio lo presenta en cada RPC; `dbproxy` valida token y permisos.
- Un desarrollador experto mantiene `dbproxy`, no cada servicio.

---

# Aislamiento por usuario: el trade-off

- OKWS **no** aísla por usuario: crear un proceso por usuario es costoso.
- El costo de un proceso supera al de atender una solicitud HTTP.
- Consecuencia: un servicio no ve datos de usuarios que nunca lo usaron.
- Un servicio rara vez usado y con bugs causa menos daño.
- Un servicio comprometido debe esperar a que los usuarios inicien sesión.
- Más tiempo para detectar el ataque y recuperarse.
- Aislamiento por usuario es más fuerte, pero más caro; OKWS elige el balance.

---

# Contenedores y Lab 1

- Lab 1 usa contenedores Linux (LXC), que no existían cuando se creó OKWS.
- Dan la ilusión de una VM sin el costo de una VM.
- Un contenedor es un proceso fuertemente aislado:
  - espacios de nombres del kernel limitados,
  - llamadas al sistema limitadas,
  - sistema de archivos propio.
- Los contenedores del Lab 1 son **no privilegiados**.
- Aun siendo root dentro, el proceso tiene privilegios limitados.
- Salir de un contenedor es más difícil que escapar de un simple *chroot*.

---

# Contenedores para separar privilegios

- Convertir una aplicación de proceso único en una aplicación "distribuida".
- Un contenedor por servicio, con los archivos correctos y su propia IP.
- Comunicación entre contenedores por RPC sobre TCP.
- Reglas de *firewall* limitan qué contenedor habla con cuál.
- `zookld` cumple el rol de `okld` en el Lab 1.
- Es la misma idea de OKWS, con mejor aislamiento y más fácil de operar.
- La arquitectura de Google lleva la misma lógica a máquinas físicas.

---

# OKWS hoy y resumen

- OKWS probablemente sigue en OkCupid, pero no se generalizó.
- C++ no es popular para web; las herramientas UNIX de aislamiento son difíciles.
- La partición fina choca con el desarrollo rápido y la evolución.
- Poco útil si solo tienes un servicio importante; su versión open source fue deprecada.
- La idea sobrevive: balanceadores, login separado, DB de claves aparte.
- Ejemplos actuales: `ssh-agent`, procesos por frame en Chrome, *seccomp*, contenedores.
- **Separar privilegios sigue siendo una técnica fundamental.**

---

# Pregunta de prueba 1

**¿Por qué el Plan A (encontrar y corregir bugs) no basta?**

**Respuesta:**
- La historia muestra que los desarrolladores seguirán creando bugs.
- Un solo error en un monolito puede exponer toda la base de datos.
- No se puede garantizar ausencia de fallos en código grande y complejo.
- Por eso se diseña para limitar el daño **cuando** ocurra un bug.

---

# Pregunta de prueba 2

**Explique los cuatro principios de OKWS y qué ataque limita cada uno.**

**Respuesta:**
- *Chroot*: un proceso no puede nombrar archivos fuera de su cárcel.
- Usuario no privilegiado: un exploit no obtiene root ni controla otros procesos.
- Privilegios mínimos de DB: cada servicio solo ejecuta sus consultas permitidas.
- Procesos independientes: un fallo en un servicio no arrastra a los demás.

---

# Pregunta de prueba 3

**¿Por qué los servicios hablan con `dbproxy` y no directamente con la base de datos?**

**Respuesta:**
- La DB acepta SQL arbitrario; un servicio comprometido podría leerlo o cambiarlo todo.
- `dbproxy` recibe RPC y genera el SQL, evitando inyección desde el servicio.
- Mantiene la matriz servicio/consulta, donde vive la política de acceso.
- Valida el token secreto de cada servicio antes de autorizar la operación.

---

# Pregunta de prueba 4

**¿Qué trade-off implica no aislar por usuario y cómo lo mejora un contenedor?**

**Respuesta:**
- Aislar por usuario es costoso: crear o mantener un proceso por usuario.
- OKWS prioriza rendimiento y acepta que un servicio vea solo usuarios activos.
- Eso reduce el daño y da tiempo para detectar un compromiso.
- Los contenedores añaden aislamiento fuerte (namespaces, filesystem, red) con bajo costo.
