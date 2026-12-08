---
marp: true
theme: default
paginate: true
backgroundColor: #fff
backgroundImage: url('../../assets/hero-background.svg')
style: |
  section {
    font-size: 24px;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    align-items: flex-start;
    padding: 44px 60px;
  }

  h1 {
    font-size: 1.55em;
    margin-bottom: 0.3em;
  }

  h2 {
    font-size: 1.25em;
  }

  p, li {
    line-height: 1.35;
  }

  table {
    font-size: 0.78em;
    border-collapse: collapse;
  }

  th, td {
    padding: 4px 10px;
  }

  pre {
    font-size: 0.68em;
    line-height: 1.2;
    width: 100%;
  }

  code {
    font-size: 0.95em;
  }

  ul ul li, ol ol li {
    color: #666666;
    font-size: 0.9em;
  }

  ul ul ul li, ol ol ul li {
    color: #666666;
    font-style: italic;
    font-size: 0.82em;
  }

  ul ul, ol ol {
    opacity: 0.85;
  }

  section.dense {
    font-size: 20px;
  }

  section.dense table {
    font-size: 0.72em;
  }

  section.dense p, section.dense li {
    line-height: 1.25;
  }
---

# Análisis de Seguridad

### IIC2531 — Laboratorio 01

**Solución de referencia**

De objetivos y activos a políticas, mecanismos y brechas:
seis sistemas, un mismo método.

<!-- Material de referencia: hay más de un análisis correcto si el orden y las decisiones se justifican. -->

---

# Qué pide el laboratorio

- Un archivo `.md` con los **seis escenarios**, usando la plantilla de respuesta.
- Por escenario: orden de prioridad justificado, **≥ 3 adversarios**, **≥ 5 políticas**, **≥ 3 mecanismos** y análisis de brechas.
- No se escribe código: se evalúa el razonamiento y la precisión.
- Este deck es una **solución de referencia**: muestra un análisis defendible, no la única respuesta posible.
- Regla de oro: si una frase sirve para cualquier sistema, no sirve para este sistema.

---

# El método: siete piezas

1. **Objetivo:** ¿qué debe lograr el sistema? ¿Cómo se ordenan confidencialidad, integridad y disponibilidad?
2. **Activos:** ¿qué dato, estado o función importa y qué pasa si se filtra, altera o cae?
3. **Atacantes:** ¿quién puede atacar, con qué cuenta, acceso, recursos y motivación?
4. **Fuera de alcance:** ¿qué no se defiende y por qué? Es parte del contrato del modelo.
5. **Política:** ¿quién puede hacer qué, sobre qué objeto y bajo qué condición?
6. **Mecanismo:** ¿qué software o hardware hace cumplir esa regla?
7. **Brechas:** ¿qué adversario, activo o condición queda sin cubrir?

---

# Objetivo: C, I, D y su orden

- **Confidencialidad:** el adversario no aprende información secreta.
- **Integridad:** el adversario no corrompe el estado del sistema.
- **Disponibilidad:** el sistema sigue funcionando a pesar del adversario.
- El orden no se elige por intuición: se elige por **consecuencia** y **costo de recuperación**.
- Se escribe como `Integridad > Confidencialidad > Disponibilidad` y se justifica en una frase.
- El orden cambia el diseño: si manda integridad, habrá aprobaciones y registros inmutables; si manda disponibilidad, habrá modo offline y réplicas.

---

# Modelo de amenaza: activos y adversarios

- **Activos:** datos, estado, dinero, credenciales, reputación y funciones del sistema.
- **Atacantes considerados:** mínimo tres, con capacidades distintas.
  - Externo sin cuenta: fuerza bruta, phishing, exploits.
  - Usuario autenticado: cambia IDs, abusa del flujo legítimo.
  - Insiders: ayudante, recepcionista, técnico, administrador o soporte.
  - Atacante con acceso físico: laptop, candado, puerta, recinto.
- **Fuera de alcance:** datacenter, sistema operativo, coerción física, estados-nación. Se declara y se justifica.
- **Supuestos:** TLS no está roto, el servidor no está comprometido, el reloj es confiable.

---

# Política: reglas verificables

- Estructura mínima: **sujeto + acción + objeto + condición**.
- "Solo el dentista con una atención registrada en los últimos 12 meses puede leer la ficha clínica" es una política.
- "El acceso debe ser adecuado" no es una política: no se puede probar ni auditar.
- Al menos cinco reglas, incluyendo **prohibiciones explícitas**.
- Las políticas describen el *qué*; no nombran tecnologías.
- Si dos personas razonables no pueden decidir si una acción cumple la regla, la regla está mal escrita.

---

# Mecanismo: cómo se hace cumplir

- Es el software o hardware que **implementa** la política: RBAC, ABAC, MFA, TLS, cifrado, tokens firmados, logs, rate limiting, listas offline.
- Una política puede necesitar varios mecanismos; un mecanismo puede cubrir varias políticas.
- Conviene clasificarlos: **preventivos** (bloquean), **detectivos** (registran) y **correctivos** (restauran).
- Si no puedes nombrar el mecanismo, la política todavía es una intención.
- El mecanismo también tiene supuestos: una lista offline firmada asume que la clave no se filtró.

---

# Análisis de brechas

- **Política sin mecanismo:** la regla existe, pero nadie la hace cumplir.
- **Mecanismo sin política:** hay tecnología, pero no está claro qué protege ni contra quién.
- **Adversario sin control:** está en el modelo de amenaza y ninguna regla lo cubre.
- **Falla del mecanismo:** ¿qué pasa si el log se cae, el offline se desincroniza o la cuenta se comparte?
- Una brecha no es una lista de deseos: se ata a un adversario, un activo y un impacto.
- La mejora debe ser concreta: cifrado de disco, doble aprobación, identidad individual, reconciliación.

---

# Ejemplo resuelto: notas de IIC2531

**Objetivo: Integridad > Confidencialidad > Disponibilidad**

- **Integridad:** un estudiante no puede cambiar su nota ni la de otros; una nota incorrecta tiene consecuencias académicas.
- **Confidencialidad:** cada estudiante ve solo sus notas; hay datos personales y regulaciones.
- **Disponibilidad:** una caída temporal es tolerable; las notas se consultan después.

**Modelo de amenaza**

- Estudiante curioso: cuenta válida, manipula URLs, busca bugs en la web.
- Atacante externo: sin cuenta, fuerza bruta, intercepta tráfico, explota el servidor.
- Ayudante malicioso o comprometido: acceso legítimo al archivo, laptop robada con copia local.
- **Fuera de alcance:** datacenter del DCC, sistema operativo del servidor, coerción física.

---

# Notas: política y mecanismo

| Política | Mecanismo |
|---|---|
| Solo ayudantes autenticados leen y escriben el archivo completo | RBAC en la aplicación; el archivo no se sirve por web |
| Cada estudiante ve únicamente su propia nota | Consulta filtrada por el RUT de la sesión; nunca se expone la lista |
| Toda modificación queda registrada | Log append-only con usuario, timestamp y diff |
| Contraseñas de al menos 12 caracteres y no filtradas | Validación contra HaveIBeenPwned; hash con Argon2 |
| Sesiones expiran a los 30 minutos de inactividad | JWT con expiración; renovación con re-autenticación |
| Acceso solo desde red universitaria o VPN | Firewall por rangos IP; HTTPS obligatorio con TLS 1.3 |

---

# Notas: brechas y lección

- **Laptop de ayudante robada:** la política no cubre copias locales. Mejora: prohibir descargas completas o exigir cifrado de disco.
- **Ayudante malicioso:** el log detecta, pero no previene. Mejora: doble aprobación para cambios de nota.
- **Ingeniería social:** ningún mecanismo impide que un ayudante comparta su contraseña. Mejora: capacitación y consecuencias disciplinarias.
- **Lección:** la brecha más importante no siempre es técnica; a veces es una política que no cubre un canal humano.

---

<!-- _class: dense -->

# Escenario 1 — Clínica dental

**Activo principal:** ficha clínica (diagnósticos, notas, tratamientos). **Integridad > Confidencialidad > Disponibilidad**: un tratamiento mal registrado daña al paciente; filtrar la ficha viola su privacidad; una caída se recupera al volver.

- **Adversarios:** paciente con cuenta que cambia el `id` de la URL; apoderado que consulta fichas de menores no vinculados; recepcionista que exporta la agenda completa; externo con credenciales filtradas.
- **Política:** el paciente solo ve su ficha y sus reservas; el apoderado solo ve a sus pupilos; recepción gestiona agenda y pagos, nunca notas clínicas; el dentista solo accede a pacientes con atención registrada; todo cambio de ficha queda auditado.
- **Mecanismo esperado:** RBAC + ABAC por vínculo paciente–dentista; IDs opacos y verificación en servidor; MFA para personal; log inmutable; cifrado en reposo.
- **Brecha probable:** recepción comparte una cuenta y usa WhatsApp para formularios médicos. El rol no distingue personas y el dato sale del sistema. Mejora: identidad individual y canal autorizado, no WhatsApp.

---

<!-- _class: dense -->

# Escenario 2 — Payroll para pymes

**Activo principal:** nómina, cuentas bancarias y archivo mensual de transferencias. **Integridad > Confidencialidad > Disponibilidad**: un cambio de cuenta o sueldo mueve dinero real; filtrar salarios es grave, pero una caída se reprograma.

- **Adversarios:** administrador de RR.HH. malicioso o comprometido; contador externo que trabaja para varias empresas; empresa vecina que intenta acceder por un `tenant_id` ajeno; soporte con acceso amplio; externo.
- **Política:** toda consulta exige `tenant_id` y pertenencia; cambiar una cuenta bancaria requiere doble aprobación y aviso al empleado; una nómina cerrada no se edita; soporte no ve montos y su acceso es temporal y aprobado por el cliente; el archivo bancario lo genera solo el job automático.
- **Mecanismo esperado:** row-level security por empresa; workflow de aprobación con roles separados; tokenización de cuentas; MFA; audit log; conciliación automática del archivo; rate limiting.
- **Brecha probable:** el contador externo tiene una sola cuenta para varias empresas y cruza tenants de forma legítima; la doble aprobación puede recaer en la misma persona; el CSV descargado queda sin control en un escritorio.

---

<!-- _class: dense -->

# Escenario 3 — Portal de resultados médicos

**Activo principal:** resultado validado, informe clínico y registro de accesos. **Integridad > Confidencialidad > Disponibilidad**: un resultado erróneo puede provocar un tratamiento peligroso; una filtración estigmatiza; una caída retrasa, pero se puede repetir el examen.

- **Adversarios:** médico con cuenta comprometida o curioso que consulta pacientes que no atiende; paciente que cambia el ID del resultado; técnico que edita después de validar; externo; funcionario que filtra un PDF.
- **Política:** nada se libera sin validación médica; el médico solo ve pacientes con orden vigente; el técnico crea, pero no edita lo validado (corrección versionada); toda lectura queda auditada con propósito; `break-glass` exige justificación; la descarga es de un solo uso.
- **Mecanismo esperado:** máquina de estados borrador → validado → liberado; ABAC con la orden médico–paciente; versionado firmado; audit log; MFA; PDF con marca de agua y token efímero.
- **Brecha probable:** la orden puede estar desactualizada; los consultorios comparten cuentas; el `break-glass` no siempre se revisa; el PDF se reenvía por correo. La urgencia choca con la validación previa.

---

<!-- _class: dense -->

# Escenario 4 — Tickets QR para conciertos

**Activo principal:** el derecho de admisión único, es decir, el estado del ticket, no la imagen del QR. **Integridad > Disponibilidad > Confidencialidad**: un QR copiado rompe el ingreso y los ingresos; la puerta debe validar con mala conexión; los datos del comprador importan menos.

- **Adversarios:** revendedor que copia un QR y lo vende varias veces; bot que compra miles de entradas; usuario que transfiere el ticket y usa el original; guardia que reutiliza un escaneo; falsificador de QR.
- **Política:** cada ticket tiene un estado único; transferir invalida el QR anterior y emite uno nuevo; solo el titular actual transfiere; hay límite por cuenta y tarjeta en la preventa; el escaneo consume el ticket de forma atómica; sin conexión se usa una lista firmada y se reconcilia al volver.
- **Mecanismo esperado:** QR firmado con `ticket_id`, `event_id` y nonce; servidor como fuente de verdad con operación atómica; caché firmada en la app del guardia; device binding; rate limiting y CAPTCHA; auditoría de escaneos.
- **Brecha probable:** dos puertas offline pueden aceptar el mismo QR y solo descubrirlo al sincronizar; un screenshot se comparte antes del evento; la reventa fuera de la plataforma no se puede impedir; los bots usan cuentas y tarjetas reales.

---

<!-- _class: dense -->

# Escenario 5 — Bicicletas compartidas

**Activo principal:** estado del viaje y comando de desbloqueo del candado (derecho de uso y cobro). **Integridad > Confidencialidad > Disponibilidad**: desbloquear gratis o falsificar el fin del viaje rompe el negocio; el historial de ubicación permite acosar; una bici fuera de servicio se reemplaza.

- **Adversarios:** usuario que falsifica el fin de viaje o el GPS para no pagar; atacante físico que fuerza o replica el candado o el QR; técnico con privilegios de desbloqueo; externo que replica la API; ladrón de la bicicleta.
- **Política:** se desbloquea solo con pago válido y un viaje activo; un usuario tiene un viaje a la vez; el servidor es la autoridad del inicio, fin y tarifa; el técnico desbloquea solo con ticket y dentro de una geocerca; la bici se bloquea si pierde contacto más de 10 minutos; la ubicación exacta es solo para operaciones.
- **Mecanismo esperado:** TLS con autenticación mutua bici–servidor; comandos firmados con nonce y expiración; firmware firmado; GPS y geocerca; detección de anomalías; bloqueo remoto; cifrado del historial.
- **Brecha probable:** operar offline permite replay o un fin de viaje no reportado; el técnico puede desbloquear fuera de ticket; el GPS se puede falsear; desconectar la batería oculta la bici; el daño físico queda fuera del modelo.

---

<!-- _class: dense -->

# Escenario 6 — Escenario propio: UCampus

**Activo principal:** historial académico y credenciales institucionales (SSO). **Integridad > Confidencialidad > Disponibilidad**: una nota alterada es un daño académico directo; el historial es privado; el portal puede caer en periodos de baja demanda.

- **Adversarios:** estudiante que intenta cambiar su nota; exalumno cuya cuenta sigue activa; phisher que roba credenciales del SSO; administrativo con acceso amplio; externo.
- **Política:** solo el docente asignado al curso edita notas; el estudiante ve solo su historial; un cambio de nota requiere justificación y segunda aprobación; el personal usa MFA; las cuentas de exalumnos se desactivan al egresar; las descargas llevan marca de agua.
- **Mecanismo esperado:** SSO con SAML/OIDC; RBAC por rol y curso; workflow de cambio con aprobación; auditoría; MFA; WAF y rate limiting; revocación centralizada de cuentas.
- **Brecha probable:** docentes que comparten una cuenta; phishing del SSO; integraciones que confían en el RUT sin verificar; exportaciones a Excel; roles históricos que nunca se revocan. *Cada estudiante debe elegir su propio sistema y repetir el análisis.*

---

<!-- _class: dense -->

# Los seis, en una mirada

| Escenario | Activo principal | Prioridad | Brecha dominante |
|---|---|---|---|
| Clínica dental | Ficha clínica | I > C > D | Personal sin identidad individual; canales informales |
| Payroll pymes | Nómina y cuentas bancarias | I > C > D | Cruce legítimo entre tenants; aprobación ficticia |
| Resultados médicos | Resultado validado | I > C > D | Orden desactualizada; PDF fuera del portal |
| Tickets QR | Estado único del ticket | I > D > C | Offline duplicado; screenshot; reventa externa |
| Bicicletas | Estado del viaje y candado | I > C > D | Replay offline; GPS falso; técnico sin límite |
| UCampus (propio) | Historial y credenciales SSO | I > C > D | Cuentas compartidas; phishing; roles no revocados |

**Patrón:** casi todas las brechas nacen de un usuario **autorizado** al que el mecanismo no distingue, o de una **condición operativa** (offline, urgencia, canal informal) que la política no contempla.

---

# Errores comunes

- **Confundir objetivo con política:** "el sistema debe ser seguro" no dice qué se protege ni de quién.
- **Nombrar tecnología sin política:** "usar bcrypt" sin explicar qué regla implementa ni contra qué ataque.
- **Modelo de amenaza sin capacidades:** listar "hackers" sin decir qué cuenta, acceso o recurso tienen.
- **Olvidar al insider:** el atacante con acceso legítimo suele ser el más peligroso y el menos modelado.
- **Suponer el flujo feliz:** ignorar IDOR, URLs adivinables, cuentas compartidas y exportaciones.
- **Priorizar solo confidencialidad:** ignorar integridad y disponibilidad empobrece el análisis.
- **Políticas no verificables:** "acceso adecuado", "datos protegidos", "usuarios confiables".
- **Brechas como deseos:** "mejorar la seguridad" no es una mejora; debe nombrar mecanismo y adversario.

---

# De débil a específico

| Débil | Específico |
|---|---|
| "El sistema debe ser seguro" | "Solo el dentista con atención registrada puede leer la ficha clínica" |
| "Usar cifrado" | "Las fichas se cifran en reposo con AES-256; la clave solo la usa el servicio de fichas" |
| "Los usuarios no ven datos ajenos" | "Toda consulta a `/resultados/{id}` valida que el id pertenezca al paciente o a un médico con orden vigente; si no, responde 404" |
| "Autenticación fuerte" | "El personal usa MFA; las sesiones expiran a los 15 minutos y se revocan al despedir a alguien" |
| "Auditar cambios" | "Log append-only con usuario, timestamp, valor anterior y valor nuevo; retención de 1 año" |
| "Validar tickets" | "El escaneo consume el ticket en una operación atómica; sin red se usa una lista firmada con expiración" |

---

# Preguntas de razonamiento (1–2)

**1. ¿Por qué en las notas del curso se prioriza integridad sobre confidencialidad?**

> Porque una nota alterada daña directamente el registro académico y es difícil de reconstruir; una filtración afecta la privacidad, pero no cambia la nota. El orden sigue la consecuencia y el costo de recuperación, no la intuición.

**2. Un sistema tiene RBAC perfecto, pero todos los ayudantes comparten una cuenta. ¿Qué falla: política, mecanismo o modelo?**

> Falla la identidad y, con ella, el mecanismo: RBAC no puede distinguir personas y la auditoría atribuye todo a la misma cuenta. Se necesita cuenta individual, MFA y una política que prohíba compartirlas.

---

# Preguntas de razonamiento (3–4)

**3. En tickets QR, ¿por qué firmar el QR no basta para evitar la duplicación?**

> La firma prueba autenticidad, no unicidad. Un QR copiado sigue siendo válido. Se necesita estado en el servidor y un consumo atómico; offline, una lista firmada con expiración y reconciliación posterior.

**4. Si una bicicleta pierde conexión, ¿debe permitir desbloquear o bloquearse? Justifica según el objetivo.**

> Con integridad primero, el desbloqueo debe fallar cerrado: sin servidor no hay viaje nuevo. El término del viaje sí puede registrarse offline con un recibo firmado y reconciliarse. La disponibilidad no justifica regalar viajes.

---

# Checklist antes de entregar

- [ ] Cada escenario declara el **orden C/I/D** y lo justifica con consecuencias.
- [ ] Hay **≥ 3 adversarios** con capacidades distintas, incluido un insider.
- [ ] Hay **≥ 5 políticas** con sujeto, acción, objeto y condición.
- [ ] Cada política tiene al menos un **mecanismo** identificable.
- [ ] Hay **fuera de alcance** explícito y coherente con el modelo.
- [ ] El análisis de brechas ata un adversario a un activo y a una mejora concreta.
- [ ] Ninguna frase podría copiarse sin cambios a otro escenario.

**Solución de referencia — IIC2531, 2026-2**
