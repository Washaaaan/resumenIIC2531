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
    width: 500px;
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

# Aislamiento de fallas de software: WebAssembly

---

# Objetivo: ejecutar código rápido en aplicaciones web

- JavaScript es universal, pero no siempre es la mejor opción
  - Código de alto rendimiento
  - Aplicaciones escritas en otros lenguajes
- El mecanismo debe ser agnóstico al lenguaje
  - Un runtime de Rust no debería limitarnos a programas en Rust
- El código debe estar aislado
  - Un sitio no puede manipular datos de otro sitio
  - Un sitio no puede manipular datos de la computadora del usuario

---

# ¿Por qué SFI? Aislamiento de fallas de software

- Otros mecanismos tienen requisitos
  - `chroot`, UIDs y namespaces necesitan root o configuración previa
  - Firecracker solo funciona en Linux; las VMs requieren virtualización de hardware
  - Los contenedores exigen Docker/LXC e interfaces de red virtuales
- **SFI** no depende del soporte del SO ni del hardware
  - No requiere privilegios especiales para desplegar
  - Puede resistir incluso algunos errores de hardware o del SO
- Requiere cooperación entre desarrolladores y runtime
  - No se puede tomar un binario existente y ejecutarlo aislado
  - A diferencia de contenedores o VMs, que sí ejecutan aplicaciones existentes
- El compilador y el runtime son parte de la base de confianza

---

# SFI

![width:800px align-center](../assets/clase07/sfi.png)

---

# Flujo de trabajo de WebAssembly

- Código de aplicación, por ejemplo en C
  - Se compila con un compilador que genera WebAssembly
- Se obtiene un módulo o archivo WebAssembly
  - El navegador lo valida, incluyendo verificaciones de tipos
  - Luego el runtime lo ejecuta
- El resultado es código nativo capaz de ejecutar el módulo
  - La validación ocurre una vez, antes de ejecutar
  - El código nativo generado debe respetar el sandbox

---

# Módulo WebAssembly

- **Funciones:** contienen todo el código del módulo
- **Globales:** variables globales del módulo
- **Tablas:** destinos de punteros a función
- **Memoria:** región contigua que crece desde 0 hasta `sz`
- **Importaciones y exportaciones**
  - Una función puede marcarse como exportada
  - También se pueden importar funciones del entorno

---

# Desafío: rendimiento + aislamiento

- Un intérprete puede ejecutar cualquier código de forma segura
  - JavaScript funciona en buena medida así
  - Incluso se podría emular x86 con QEMU en el navegador
- El intérprete impide acceder fuera del límite de aislamiento
  - Pero es lento, y el objetivo es alto rendimiento
- Aislar x86 nativo arbitrario es difícil
  - Hay que evitar syscalls y accesos fuera del módulo
  - Las instrucciones de longitud variable complican la validación
  - En ejecución hay saltos y accesos a memoria calculados
  - Sin apoyo del hardware no se controlan las direcciones resultantes

---

# ¿Por qué WebAssembly es más verificable que x86?

- Su diseño permite un intérprete/JIT simple y de alto rendimiento
- Es una ISA pequeña, tipada y con instrucciones de longitud fija
  - El validador puede revisar tipos y estructura antes de ejecutar
- El control de flujo es estructurado
  - No hay saltos arbitrarios a direcciones calculadas
- La memoria es lineal y acotada
  - Los accesos se pueden verificar con límites conocidos
- El compilador puede emitir código nativo seguro sin analizar x86 arbitrario

---

# Estado accesible: globales y locales

- El código WebAssembly solo puede acceder a:
  - Valores del stack
  - Variables locales
  - Variables globales
  - Memoria heap, que crece desde 0
- **Globales:** se conoce su cantidad en tiempo de compilación
  - El acceso usa un offset constante ya verificado
  - Escribir valores arbitrarios en un global no rompe el aislamiento
- **Locales:** cada función tiene una cantidad constante y conocida
  - Los argumentos también cuentan como locales
  - El offset se verifica en tiempo de compilación

---

# Stack y control de flujo estructurado

- Las locales y los valores de stack viven en el stack nativo
  - También hay direcciones de retorno y registros guardados
- En cada punto se conoce la profundidad del stack de WebAssembly
  - Los flujos convergentes deben coincidir en el contenido del stack
- Beneficio 1: se verifica hasta dónde puede acceder el código
- Beneficio 2: el compilador sabe dónde están las locales
  - Puede saltar los valores de stack y calcular el offset correcto
- La verificación de tipos de función asegura que el llamador entregó los argumentos necesarios
  - Si no, la función podría leer o escribir el stack de runtime, incluida la dirección de retorno

---

# Verificación de límites de memoria

- Ejemplo: `i64.store` escribe 8 bytes en una dirección `A`
  - Se debe garantizar que `A` hasta `A+7` estén dentro de la memoria
- Código compilado típico:
  - `if a+8 >= memsz { panic }`
  - Luego se realiza el store
- El compilador puede eliminar verificaciones repetidas
  - Para `a[0]` a `a[3]`, basta comprobar una vez `a + 4*8`
  - Después ejecuta los cuatro stores
- La verificación protege el estado fuera del sandbox
  - No impide un buffer overflow dentro del propio módulo

---

# Uso inteligente de memoria virtual

- La especificación limita la memoria a 4 GB
- La dirección de `i64.store` es un entero sin signo de 32 bits
  - Además puede incluir un offset estático
  - La operación completa es `*(membase + address + offset) = value`
- `address` y `offset` son de 32 bits
  - La dirección resultante puede llegar a 8 GB desde `membase`
- Truco: reservar 8 GB de memoria virtual para todas las direcciones posibles
  - Si el acceso excede la memoria asignada, se produce un page fault
  - Se evita comparar límites en cada acceso y se mantiene el rendimiento

---

# Integridad de flujo de control (CFI)

- **Saltos directos:** el compilador dirige el salto al código traducido correcto
- **Llamadas de función:** se prepara el stack como la función objetivo espera
  - Argumentos y dirección de retorno en la posición correcta
  - La verificación de tipos garantiza la cantidad de argumentos
- **Llamadas indirectas:** se usa una tabla de destinos
  - El compilador asegura que todos los destinos son funciones válidas
  - `call_indirect` salta solo a entradas válidas de la tabla
- El código generado nunca salta fuera del sandbox ni a código mal alineado

---

# SFI aplicado a Wasm

![width:800px align-center](../assets/clase07/sfi_wasm.png)

---

# Rendimiento y soporte en navegadores

- WebAssembly puede traducirse a código nativo
  - Aritmética básica suele mapearse casi uno a uno
  - Las verificaciones adicionales se agregan solo donde se necesitan
- Está ampliamente soportado
  - Firefox, Chrome, Safari, variantes móviles, Edge
- Se usa en aplicaciones serias
  - Por ejemplo, Adobe Photoshop en la web
- Hay actividad constante en nuevas características
  - Hilos, instrucciones vectoriales y otras propuestas

---

# Usos fuera del navegador

- CDNs como Fastly y Cloudflare ejecutan WebAssembly en el edge
  - Código cerca del usuario que hace la solicitud
  - Objetivo similar a AWS Lambda, con bajo overhead de inicio
  - Se compila una vez y el binario inicia rápido
- Cloudflare también usa sandboxing a nivel de JavaScript
- WASI define una interfaz estándar entre el módulo y el sistema
  - Permite ejecutar Wasm en servidores y herramientas de línea de comandos

---

# Vulnerabilidades del sandbox y límites

- El compilador/runtime es parte de la base de confianza
  - Un bug suyo puede romper el aislamiento
- Ejemplo real: optimización de accesos de 32 bits
  - Al recargar un valor de 32 bits desde el stack se extendió con signo
  - `0x80000000` se convirtió en `0xffffffff80000000`
  - El acceso terminó restando de la base de memoria
- Mitigación: reducir la TCB con un verificador del binario generado
  - VeriWasm para Lucet/Wasmtime es un ejemplo
- Límites: no hay seguridad de memoria dentro de un módulo
  - Un programa C puede sufrir buffer overflow y comportarse mal
  - Pero no puede afectar el resto del sistema

---

# Resumen

- SFI permite aislamiento a nivel de lenguaje, independiente del SO y del hardware
- Puede tener menor overhead que el aislamiento de SO/HW
  - Menores costos de cambio de contexto
- WebAssembly hace más fácil la tarea del compilador y del runtime
  - Tipos, control estructurado, memoria lineal y CFI
- Un compilador o runtime correcto es crítico para la seguridad
- El sandbox protege el sistema, no la memoria interna del módulo

---

# Pregunta 1: ¿Qué es SFI y en qué se diferencia de contenedores o VMs?

**Respuesta:**
- SFI logra aislamiento a nivel de software, sin depender de privilegios ni soporte del SO/hardware.
- Requiere que el código sea compilado y ejecutado por un runtime cooperativo; no ejecuta binarios existentes tal cual.
- Contenedores y VMs sí pueden ejecutar aplicaciones ya existentes, pero dependen de configuración del sistema o de virtualización de hardware.
- El compilador y el runtime pasan a formar parte de la base de confianza.

---

# Pregunta 2: ¿Cómo verifica WebAssembly los accesos a globales, locales y memoria?

**Respuesta:**
- Globales y locales tienen cantidad y offsets conocidos en tiempo de compilación; el compilador emite accesos ya verificados.
- El control de flujo estructurado permite conocer la profundidad del stack y ubicar las locales sin corromper la dirección de retorno.
- En memoria, se comprueba que el rango accedido esté dentro de `memsz`; las verificaciones repetidas se pueden agrupar.
- La memoria virtual reserva espacio para todas las direcciones posibles y usa page faults como barrera.

---

# Pregunta 3: ¿Por qué el control de flujo estructurado y CFI son importantes?

**Respuesta:**
- El flujo estructurado permite verificar en compilación cuántos valores hay en el stack y hasta dónde se puede acceder.
- CFI garantiza que el código generado solo salte a código traducido y válido, nunca fuera del sandbox.
- Las llamadas directas se dirigen al código correcto; las indirectas usan una tabla de destinos validados.
- La verificación de tipos de función evita que una función lea o escriba argumentos o direcciones de retorno que no le corresponden.

---

# Pregunta 4: ¿Qué límites y riesgos tiene el sandbox de WebAssembly?

**Respuesta:**
- No proporciona seguridad de memoria dentro del módulo: un buffer overflow en C puede corromper el heap interno.
- Un bug en el compilador o runtime puede escapar del sandbox, como el error de extensión de signo en un acceso de 32 bits.
- Se puede reducir la base de confianza usando un verificador independiente del binario generado.
- El aislamiento protege al resto del sistema, pero no garantiza el comportamiento correcto del programa aislado.
