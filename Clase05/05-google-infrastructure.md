---
marp: true
theme: default
paginate: true
backgroundColor: #fff
backgroundImage: url('../assets/hero-background.svg')
style: |
  section {
    font-size: 24px;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    align-items: flex-start;
    padding-top: 50px;
  }

  section h1 {
    margin-bottom: 12px;
  }

  section > ul,
  section > ol {
    margin-top: 0;
    margin-bottom: 8px;
    padding-left: 34px;
  }

  section > ul > li,
  section > ol > li {
    margin: 7px 0;
  }

  section ul ul,
  section ol ol {
    margin-top: 3px;
    margin-bottom: 3px;
    opacity: 0.8;
  }

  section ul ul li,
  section ol ol li {
    color: #666666;
    font-size: 0.9em;
  }

  section ul ul ul li,
  section ol ol ol li {
    color: #666666;
    font-style: italic;
    font-size: 0.8em;
  }

  /* Callouts are semantic: comparison/table conclusions and explicit takeaways. */
  section:has(> table) > p:not(:has(img)),
  section.takeaway > p:not(:has(img)) {
    width: 100%;
    box-sizing: border-box;
    margin-top: 12px;
    padding: 11px 16px;
    border-left: 5px solid #2e90fa;
    background: #eef4ff;
    font-size: 0.92em;
  }

  section table {
    width: 100%;
    font-size: 0.86em;
  }

  /* High-level learning objective: one thesis plus three outcome cards. */
  section.objective-slide {
    justify-content: center;
    padding: 48px 66px;
  }

  section.objective-slide h1 {
    margin-bottom: 20px;
    font-size: 46px;
  }

  section.objective-slide > p:first-of-type {
    width: 100%;
    box-sizing: border-box;
    margin: 0;
    padding: 20px 24px;
    border-left: 7px solid #2e90fa;
    background: #eef4ff;
    font-size: 28px;
    line-height: 1.3;
  }

  section.objective-slide > p:nth-of-type(2) {
    margin: 22px 0 10px;
    color: #475467;
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  section.objective-slide > ul {
    width: 100%;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  section.objective-slide > ul > li {
    min-height: 94px;
    box-sizing: border-box;
    margin: 0;
    padding: 15px 17px;
    border-top: 4px solid #2e90fa;
    border-radius: 4px;
    background: #f8fafc;
    color: #344054;
    font-size: 18px;
    line-height: 1.3;
  }

  section th,
  section td {
    padding: 9px 12px;
    vertical-align: middle;
  }

  section:has(> h1:only-child) {
    font-size: 28px;
    justify-content: center;
    padding-bottom: 50px;
  }

  section:has(> p:only-child img) {
    justify-content: center;
    align-items: center;
    padding-bottom: 50px;
  }

  section:has(> p:only-child img) > p {
    width: 100%;
    margin: 0;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  section:has(> p:only-child img) img {
    max-width: 100%;
    max-height: 600px;
    object-fit: contain;
  }

  img[alt~="align-right"] {
    display: block;
    margin-left: auto;
  }

  img[alt~="align-center"] {
    display: block;
    position: static;
    max-width: 100%;
    max-height: 560px;
    margin-left: auto;
    margin-right: auto;
    object-fit: contain;
  }

  section.google-auth-controls {
    font-size: 22px;
  }

  section.google-auth-controls table {
    table-layout: fixed;
  }

  section.google-auth-controls th,
  section.google-auth-controls td {
    width: 50%;
    padding: 11px 12px;
  }

  section.google-auth-controls > p {
    margin-top: 18px;
    font-size: 28px;
  }

---

# Arquitectura de Seguridad

Diseñar sistemas para resistir ataques conocidos y desconocidos, y para contener el daño cuando algo falla.

---

<!-- _class: objective-slide -->

# Objetivo de la clase

Comprender cómo una arquitectura de seguridad combina aislamiento, autenticación, autorización y control de recursos para contener fallas y compromisos.

Al finalizar esta clase, podremos:

* Razonar sobre seguridad a nivel de arquitectura
* Explicar cómo las fronteras de confianza, identidades y permisos contienen el daño
* Analizar cómo Google aplica estos principios a escala y sus límites ante DoS

---

# Arquitectura de seguridad y caso Google

* La **arquitectura de seguridad** diseña sistemas completos, no solo parches.
  * Defiende contra ataques conocidos y busca resistir los desconocidos.
  * Contiene el daño cuando un ataque tiene éxito.
* El diseño parte de un **modelo de amenaza**.
  * Activos: datos y claves criptográficas.
  * Adversarios: atacantes externos y empleados maliciosos.
  * Capacidades supuestas: control de red y credenciales robadas.
* **Caso de estudio:** *Google Infrastructure Security Design Overview* (2024).
  * Infraestructura compartida de Google, Workspace y Google Cloud.
* **Objetivos:** evitar filtración de datos, mantener disponibilidad, permitir investigación forense y ayudar a construir aplicaciones seguras.
* Luego se eligen principios y mecanismos: aislamiento, autenticación, autorización y canales seguros.

---

# Amenazas consideradas

* **Software y redes**
  * Errores en el software de Google.
  * Redes comprometidas: cliente, Internet o red interna.
* **Identidades y dispositivos**
  * Credenciales de empleados robadas.
  * Malware en computadores o smartphones.
* **Personas y cadena de suministro**
  * Ingenieros u operadores internos maliciosos.
  * Hardware de servidor comprometido.
* **Ciclo de vida de los datos**
  * Información remanente en discos descartados.

---

# Entorno de servidor

* Los centros de datos agrupan miles de máquinas físicas.
* Las cargas se aíslan con usuarios de Linux, sandboxes, contenedores o VMs.
* **Borg** distribuye y ejecuta las cargas; es el precursor de Kubernetes.
* Los servicios se comunican principalmente mediante **RPC**.
* Los **Google Front Ends (GFE)** reciben HTTP/HTTPS y encaminan solicitudes.


---

# Aislamiento: el punto de partida

* Objetivo: por defecto, la actividad X no puede afectar a la actividad Y.
  * Incluso si X es maliciosa.
  * Incluso si Y tiene errores.
* Sin aislamiento no hay esperanza para la seguridad.
* Con aislamiento podemos permitir interacción y controlarla.

**Aislamiento por software:**

* **Usuarios de Linux:** un UID distinto por servicio; el kernel controla el acceso.
* **Sandboxes de lenguaje:** ejecutan una biblioteca en un proceso aislado con interfaz limitada.
* **Sandboxes de kernel:** gVisor intercepta llamadas antes de que lleguen al kernel del host.

---

# Aislamiento por hardware y VMs

* **Máquinas virtuales** (por ejemplo, KVM).
  * El hipervisor o VMM administra varias VMs guest.
  * Cada VM ejecuta su propio sistema operativo y aplicaciones.
* **Máquinas físicas dedicadas** para cargas especialmente sensibles.
* Las VMs permiten compartir eficientemente una máquina física.
* El VMM establece una frontera de seguridad entre VMs.
  * Una VM comprometida no debería acceder directamente a otra.
* El aislamiento no controla todas las interacciones: también hay que decidir con quién se comunica cada VM.

---

# Monitor de Referencia y sus elementos

* El aislamiento absoluto impediría colaborar; las interacciones deben pasar por un punto de control.
* **Principal:** quien solicita la operación (persona, dispositivo, programa o servicio).
* **Recurso:** aquello que se protege (servicio, método, archivo o dato).
* **Monitor:** intercepta cada solicitud, autentica, autoriza y registra.
* **Separación:** la política define quién puede hacer qué; el monitor la aplica; el recurso implementa la operación.
* Evita incrustar política en el recurso y exige **mediación completa**: sin caminos alternativos.

![width:820px align-center](../assets/clase05/reference-monitor-v2.png)

---

# ¿Siempre basta el Monitor de Referencia?

* Algunas decisiones dependen del estado interno del recurso.
  * Por ejemplo, ver una oferta solo después de una oferta mayor.
* No todos los ataques son accesos no autorizados: un **DoS** agota recursos.
* En sistemas distribuidos es difícil identificar un único monitor.
* Existen múltiples máquinas, servicios y caminos de comunicación.

El Monitor de Referencia es un modelo útil, pero no una arquitectura completa.

---

# Autenticación: personas

* El monitor recibe una solicitud de un principal y debe responder: ¿quién es?
* No basta declarar una identidad: hay que demostrar que se controla.
* **Contraseña:** demuestra conocer un secreto; puede robarse o reutilizarse.
* **Segundo factor:** añade una prueba adicional; aún puede retransmitirse mediante phishing.
* **Clave pública:** demuestra posesión de una clave privada sin compartirla.
  * Permite vincular la prueba al servicio correcto.
  * Resiste mejor el phishing.

---

# Autenticación de servicios y máquinas

* Cada servicio tiene una **identidad de servicio** con credenciales criptográficas.
* En una RPC, el cliente demuestra su identidad y verifica la del servidor.
* **ALTS** crea canales seguros entre servicios con autenticación mutua, integridad y cifrado.
* La infraestructura emite, rota y revoca las credenciales.
* Para confiar en una máquina no basta su identidad física.
  * Su SO o firmware podría estar modificado.
* **Titan** actúa como raíz de confianza y permite arranque verificado y atestación.
  * Una máquina que no supera la verificación no recibe credenciales de producción.

---

# Autorización: ACLs frente a capacidades

* Función de política: `permisos = POLÍTICA(principal, recurso)`.
* Equivalentemente, una **matriz de acceso**.
* **ACL:** una fila por recurso; responde “¿quién puede acceder a esto?”.
* **Capacidad:** una columna por principal; responde “¿qué puede hacer quien posee esto?”.

![width:860px](../assets/clase05/access-matrix-acl-capabilities-v2.svg)

Una API key acotada puede funcionar como **capacidad portadora**: quien la posee ejerce esos permisos.

---

# El costo de delegar

* Las capacidades son fáciles de delegar: basta entregar el descriptor, referencia o token.
* El problema aparece después:
  * Enumerar todos los tenedores puede ser difícil.
  * Revocar acceso requiere indirección, expiración u otro mecanismo.
* Las ACL favorecen auditabilidad y revocación.
* Las capacidades favorecen delegación y mínima autoridad.

**No hay una opción universal:** el mecanismo depende de si pesa más controlar o delegar.

---

<!-- _class: google-auth-controls -->

# Dos controles complementarios en Google

| ACL entre servicios | Ticket de usuario final |
| --- | --- |
| **Identifica:** al servicio que realiza la RPC. | **Representa:** a un usuario autenticado. |
| **Autoriza:** qué servicios pueden invocar al destino. | **Autoriza:** operaciones específicas en nombre del usuario. |
| **Aplicación:** la infraestructura RPC comprueba la ACL. | **Alcance:** permisos acotados y de corta duración. |
| **Ejemplo:** Gmail puede invocar Contactos; un servicio no autorizado, no. | **Ejemplo:** un token con alcance `Calendar.readonly` solo permite consultar el calendario. |

La solicitud debe satisfacer **ambos controles**.

---

# Del perímetro al monitor por servicio

* Modelo clásico: Internet → firewall → red interna “confiable”.
* El firewall solo protege la entrada.
* Si un atacante compromete una máquina interna, puede moverse lateralmente.
* Cruzar una defensa no debería otorgar acceso al resto.

**En Google, cada RPC vuelve a comprobarse:**

* ¿Quién llama? Se autentica al servicio.
* ¿Puede llamar? Se comprueba la ACL del destino.
* ¿Cuánto acceso recibe? Solo las RPC necesarias.
* Si se compromete, sus permisos limitados contienen el daño.


---

# DoS: límites y recursos atacados

* Autorizar correctamente no garantiza poder atender la solicitud.
* El monitor no resuelve el agotamiento de recursos ni la sobrecarga.
* Tampoco distingue por sí solo demanda legítima de ataque.
* Un atacante puede reunir una botnet y saturar el servicio.

| Recurso atacado | Ejemplo |
| --- | --- |
| **Ancho de banda** | Saturar el enlace con gran volumen de tráfico. |
| **CPU o memoria del router** | Paquetes pequeños u opciones inusuales. |
| **Memoria del servidor** | Mantener estado, como en un SYN flood. |
| **CPU del servidor** | Provocar operaciones de aplicación costosas. |

---

# Mitigación de DoS y defensa en capas

* **A escala global:** absorber y distribuir la carga con capacidad y balanceo.
* **Antes de autenticar:** minimizar trabajo y estado; autenticar cuanto antes.
* **Después de autenticar:** limitar y priorizar el consumo de recursos.

**Defensa en capas en Google:**

* Balanceadores de red reportan telemetría a un servicio central de defensa.
* El GFE aporta señales de aplicación para descartar o limitar patrones.
* Ante fuentes sospechosas se limita o se presentan desafíos, no se bloquea indiscriminadamente.
* La defensa combina capacidad, autenticación temprana y control explícito de recursos.

---

<!-- _class: takeaway -->

# Resumen

* La arquitectura define principales, recursos, fronteras de confianza y mecanismos de aplicación.
* Aislamiento, canales seguros y separación de privilegios reducen la superficie de ataque.
* El Monitor de Referencia autentica, autoriza y permite auditar cada solicitud.
* Google combina identidades de máquinas, servicios y usuarios con ACLs y tokens acotados.
* El privilegio mínimo y la simplicidad limitan el daño de un componente comprometido.
* El control de acceso no garantiza disponibilidad: DoS exige capacidad, priorización y defensa por capas.

**Idea central:** no confiar por ubicación; verificar cada solicitud y diseñar para contener el daño.

---

# Pregunta 1

¿Por qué el aislamiento es el punto de partida de una arquitectura de seguridad y qué añade el Monitor de Referencia?

**Respuesta:**

* Sin aislamiento, una actividad maliciosa o defectuosa puede afectar directamente a las demás.
* El aislamiento reduce la superficie de ataque y permite contener fallas.
* Como el aislamiento total impide colaborar, el Monitor de Referencia media las interacciones.
* El monitor autentica al principal, aplica la política y registra la decisión.

---

# Pregunta 2

¿Qué diferencia hay entre una ACL y una capacidad, y qué trade-off aparece al delegar capacidades?

**Respuesta:**

* Una ACL se organiza por recurso y responde quién puede acceder a él.
* Una capacidad se organiza por principal y responde qué puede hacer su portador.
* Delegar una capacidad es fácil: basta entregar el token o descriptor.
* Revocar y enumerar tenedores es más difícil; se requiere indirección o expiración.

---

# Pregunta 3

¿Cómo autentica Google a sus servicios y por qué no basta con verificar la identidad física de una máquina?

**Respuesta:**

* Cada servicio tiene una identidad con credenciales criptográficas gestionadas por la infraestructura.
* ALTS proporciona autenticación mutua, integridad y cifrado entre servicios.
* Una máquina podría ser reemplazada o tener firmware o software alterado.
* Titan y el arranque verificado permiten atestiguar identidad e integridad antes de emitir credenciales.

---

# Pregunta 4

¿Por qué el control de acceso no resuelve un ataque DoS y qué principios de mitigación se combinan?

**Respuesta:**

* Un DoS no necesita vulnerar la autorización: consume un recurso finito.
* El monitor puede autorizar la solicitud y aun así no poder atenderla.
* Se combinan capacidad global, autenticación temprana y limitación de recursos.
* Las defensas por capas usan telemetría de red y aplicación antes de llegar al servicio.
