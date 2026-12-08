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

  section.myllaray-slide {
    position: relative;
  }

  section.myllaray-slide ul {
    max-width: 430px;
    font-size: 0.88em;
    line-height: 1.18;
  }

  section.myllaray-slide img[alt~="myllaray-photo"],
  section.myllaray-slide img[alt~="viejito-photo"] {
    position: absolute;
    top: 128px;
    margin-left: 0;
  }

  section.myllaray-slide img[alt~="myllaray-photo"] {
    right: 318px;
  }

  section.myllaray-slide img[alt~="viejito-photo"] {
    right: 70px;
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

# ¿Qué es la seguridad computacional?

### IIC2531 — Clase 01

Construir sistemas que logren una propiedad **a pesar de un adversario**.

---

# Seguridad: un objetivo negativo

- Un sistema es **seguro** si logra alguna propiedad aunque existan ataques.
- La parte *positiva* es fácil: crear una ruta para que el usuario legítimo entre.
- La parte *negativa* es difícil: garantizar que **no exista** una ruta para el atacante.
- Ejemplo: solo los ayudantes deben leer las notas; basta una URL, pero hay que cerrar todas las demás.
- Por eso importa el pensamiento sistémico: **los detalles deciden**.

---

# El plan de alto nivel

- **Objetivo:** qué propiedad queremos preservar.
- **Modelo de amenaza:** qué puede hacer el atacante y qué queda fuera de alcance.
- **Política:** reglas que, si se cumplen, alcanzan el objetivo.
- **Mecanismo:** software/hardware que hace cumplir la política.
- La seguridad se rompe si el modelo de amenaza está equivocado.
- Formalizar que el modelo es correcto es difícil: se itera.

---

# Categorías de objetivos

- **Confidencialidad:** el adversario no aprende información secreta.
- **Integridad:** el adversario no puede corromper el estado del sistema.
- **Disponibilidad:** el sistema sigue funcionando pese al adversario.
- Un mismo sistema puede requerir las tres a la vez.
- Los objetivos se expresan como propiedades concretas: "solo Alice lee F".
- Definir el objetivo es el primer paso; sin él no hay nada que evaluar.

---

# Modelo de amenaza

- Son las **suposiciones** sobre el atacante y sus capacidades.
- Ejemplo: puede adivinar contraseñas, pero no robar físicamente el servidor.
- También define lo que **no** se defenderá: eso debe ser explícito.
- Un modelo demasiado optimista produce falsa sensación de seguridad.
- Un modelo demasiado amplio vuelve el sistema inmanejable.
- Los modelos cambian con el tiempo: cómputo, datos e IA evolucionan.

---

# Política y mecanismo

- La **política** es el plan: permisos, autenticación, flujos permitidos.
- El **mecanismo** la ejecuta: cuentas, contraseñas, ACLs, cifrado.
- La política puede incluir factores humanos fuera del alcance del mecanismo.
- A menudo hay **capas**: el mecanismo de un nivel es la política del siguiente.
- Ejemplo: permisos de archivo (mecanismo) implementan "solo el dueño lee".
- Diseñar ambos por separado ayuda a razonar sobre qué falla y dónde.

---

# Por qué es difícil

- El defensor tiene recursos y prioridades limitados; el atacante solo necesita un hueco.
- Hay que equilibrar seguridad con **conveniencia** y rendimiento.
- Las políticas, amenazas y mecanismos rara vez salen bien al primer intento.
- No se requiere seguridad perfecta: basta que el **costo del ataque supere el valor**.
- La seguridad puede incluso aumentar el valor: VPN, sandboxing, mejor usabilidad.
- Buscar técnicas que eliminen **clases enteras** de ataques, no solo parches.

---

# Falla #1: supuestos del modelo de amenaza

- El diseñador asume que un ataque no es factible, o simplemente no lo piensa.
- Suponer que el diseño es secreto: "seguridad por oscuridad"; criptografía secreta rota.
- Suponer que el usuario está atento: phishing, diálogos falsos, soporte social.
- Suponer que el usuario no entregará su 2FA: los bots de phishing lo piden por teléfono.
- Suponer un tipo de solución: CAPTCHAs derrotados por humanos baratos, no por OCR.
- Suponer cómputo constante: claves DES de 56 bits hoy son triviales.
- Suponer que cierta información seguirá siendo difícil de obtener.

---

# Supuestos que caducan: información y UI

- Las "preguntas de seguridad" eran razonables cuando la vida privada no era pública.
- Hoy redes sociales y filtraciones vuelven esas respuestas adivinables.
- Interfaces ambiguas: ataques homográficos con dominios internacionalizados.
- Código visualmente engañoso: *Trojan Source* oculta caracteres en el fuente.
- Actualizaciones: extensiones compradas, paquetes npm comprometidos, iPhone vs FBI.
- "Desconectado de Internet" no basta: Stuxnet usó USB.
- Los discos decomisionados suelen conservar datos sensibles.

---

# Qué hacer con los supuestos

- Hacer los modelos de amenaza **explícitos** para ver sus debilidades.
- Preferir modelos **simples y generales**: el secreto como base se vuelve una trampa.
- Diseñar para reducir la dependencia de supuestos frágiles.
- Ejemplos: confianza que no dependa de una CA totalmente confiable; autenticación anti-phishing.
- **Defensa en profundidad:** varios niveles con distintas suposiciones.
- Si el modelo de la aplicación falla, una auditoría de modelo más simple aún protege.
- Aislamiento de grano grueso sobrevive a permisos finos mal configurados.

---

# Falla #2: política inadecuada

- El sistema **cumple** la política, pero la política es mala.
- Tarifa ejecutiva: cambiar el boleto tras el embarque, infinitamente.
- Fairfax: un profesor puede agregar alumnos y cambiar sus claves.
- Con la clave de un profesor, un alumno agrega al superintendente y lo suplanta.
- La política efectiva era "los profesores pueden hacer cualquier cosa".
- Valores por defecto inseguros: routers con claves conocidas, buckets S3 públicos.
- Los **defaults seguros** importan porque el operador puede olvidar configurar.

---

# Falla #2: composición de políticas

- El ataque de Mat Honan encadenó Amazon, Apple y Google.
- Cada política individual parecía razonable; la **combinación** no.
- Google imprimía parte del correo de respaldo; Apple pedía dirección y 4 dígitos.
- Amazon permitía agregar una tarjeta sin autenticar y luego usarla para verificar.
- Los últimos 4 dígitos eran "secreto" en Apple, pero visibles en otros sitios.
- Cuentas con vida útil: correos reutilizados heredan identidad ajena (*use-after-free*).
- Sarah Palin: la política era "clave **o** preguntas"; no "solo si olvidó la clave".

---

# Qué hacer con los problemas de política

- **Iterar:** diseñar, observar ataques, ajustar la política.
- Analizar **casos borde** y combinaciones entre sistemas.
- Intentar romper el sistema **antes** de liberarlo.
- Buscar red teams y programas de divulgación.
- Seguir procesos de desarrollo seguro.
- Recordar que una política correcta puede requerir cambios de arquitectura.

---

# Falla #3: bugs en el mecanismo

- Los errores socavan la seguridad de forma rutinaria: ~1 bug por 1000 líneas.
- Pueden estar en el código que implementa la política.
- También en código "no relacionado" que igual es alcanzable.
- Mentalidad correcta: **cualquier bug es una explotación potencial**.
- Especialmente si no hay aislamiento alrededor del componente defectuoso.
- Añadir una verificación más solo traslada el problema: alguna quedará sin implementar.

---

# Bugs que rompen garantías

- iCloud: una API ("Find my iPhone") olvidó el rate limit de intentos.
- Con millones de intentos al día, las claves débiles caen.
- Citigroup: la URL incluía el id de cuenta y el servidor no verificaba la sesión.
- Los programadores piensan en la operación intencionada, no en la manipulada.
- Debian/OpenSSL: "arreglar" una advertencia eliminó el sembrado del PRNG.
- Android `SecureRandom` sin semilla: nonces ECDSA repetidos revelan claves privadas.
- Hardware wallet con entropía débil: la interfaz se ve bien, la suposición falla.

---

# Bugs de parsing, borrado y composición

- **Acropalypse:** recortar una captura sin truncar deja bytes de la imagen original.
- **Android Master Key:** firmar recorre el directorio central; extraer recorre los registros.
- Un ZIP puede verificar una cosa y extraer otra: parsing ambiguo.
- SSL de Moxie: `amazon.com\0.nickolai.org` y la terminación nula en C.
- El parsing es una enorme fuente de errores de seguridad.
- **Falla #4:** los ataques reales **combinan** varias debilidades en cadena.
- Un solo fallo rara vez explica un compromiso serio; la cadena sí.

---

# Aislamiento: el punto de partida

- Objetivo: por defecto, la actividad X no puede afectar a Y.
- Incluso si X es maliciosa, e incluso si Y tiene errores.
- Sin aislamiento no hay esperanza de seguridad.
- Con aislamiento podemos **permitir** interacción y controlarla.
- Tipos: hardware (procesos, contenedores, VMs), software (JS, Wasm), físico (llaves USB).
- Todo aislamiento depende de un *host* confiable: kernel, runtime o física.

---

# Compartir controlado y separación de privilegios

- El aislamiento total no suele ser lo que queremos: necesitamos interacción.
- Modelo influyente: **principal — guard — recurso**; el guard autentica, autoriza y audita.
- Desafío: sistema útil, garantías si algo se rompe y buen rendimiento.
- La **separación de privilegios** limita el daño de cada componente aislado.
- Módulos: 2 arquitecturas, 3 seguridad de software, 4 sistemas distribuidos.
- Idea central del curso: **defensa en profundidad sobre aislamiento**.


---

# Pregunta de prueba 1

**¿Por qué se dice que la seguridad es un objetivo "negativo" y qué implica para el diseño?**

**Respuesta:**
- Hay que garantizar la ausencia de caminos de acceso, no solo crear uno legítimo.
- El atacante puede elegir entre muchos ataques; el defensor debe cubrirlos todos.
- Un solo descuido basta para romper la propiedad deseada.
- Por eso se itera y se combinan capas de defensa.

---

# Pregunta de prueba 2

**Explique la diferencia entre modelo de amenaza, política y mecanismo.**

**Respuesta:**
- El modelo de amenaza describe qué puede hacer el atacante y qué queda fuera.
- La política son las reglas que, cumplidas, alcanzan el objetivo.
- El mecanismo es el software/hardware que hace cumplir la política.
- Pueden estar en capas: el mecanismo de una es la política de la siguiente.

---

# Pregunta de prueba 3

**¿Por qué una política puede ser correcta y aun así insegura? Dé un ejemplo.**

**Respuesta:**
- Porque el sistema cumple reglas que no expresan bien la intención de seguridad.
- En Fairfax, "el profesor administra su clase" equivalía a "el profesor puede todo".
- La combinación de políticas individuales puede abrir un ataque (Mat Honan).
- Los valores por defecto inseguros también son fallas de política.

---

# Pregunta de prueba 4

**¿Qué es la defensa en profundidad y por qué se relaciona con el aislamiento?**

**Respuesta:**
- Es superponer defensas con distintas suposiciones, no confiar en una sola.
- Si el modelo de una capa falla, otra capa aún puede contener el daño.
- El aislamiento es la base: separa actividades para que un fallo no se propague.
- La separación de privilegios aplica esa misma idea entre componentes.
