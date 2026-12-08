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
---

# Separación de privilegios y sandboxing del lado del servidor

### IIC2531 — Laboratorio 02

De `zookws` en un solo proceso a servicios aislados en containers LXC,
con RPC, firewall por servicio y perfiles ejecutables en WebAssembly.

> **Solución de referencia.** Este deck explica *cómo se resuelve* el laboratorio:
> decisiones de diseño, configuración esperada y justificación de cada ejercicio.

---

# El laboratorio en una página

- **Parte 1:** separar `zookfs` en servicios `dynamic` y `static` (Ej. 2–3).
- **Parte 2:** aislar autenticación en un servicio `auth` (Ej. 4–6).
- **Parte 3:** aislar saldos y transferencias en un servicio `bank` (Ej. 7–9).
- **Parte 4:** ejecutar perfiles Python en un sandbox WebAssembly (Ej. 10–12).
- Toda la separación se apoya en **containers LXC**, **RPC** y **reglas `fwrule`**.
- Verificación: `make check-lab2`; entrega: `make handin.zip`.
- Idea central: si un componente se compromete, **no debe arrastrar a los demás**.

---

# zoobar: qué hace la aplicación

- Usuarios registrados transfieren **zoobars** (créditos) entre sí.
- Pueden actualizar su perfil y consultar saldo, perfil y transacciones ajenas.
- `transfer.py` implementa la transferencia; `templates/transfer.html` es el formulario.
- `index.cgi` despacha los scripts Python; `echo` es el servicio RPC de ejemplo.

| Tabla | Contenido | Servicio dueño tras separar |
|---|---|---|
| `Person` | perfil y datos públicos | `dynamic` |
| `Cred` | hash de contraseña, salt, token | `auth` |
| `Bank` | saldo de zoobars | `bank` |
| `Transfer` | historial de transferencias | `bank` |

---

# zookws: piezas y flujo de una petición

- `zookld.py`: lanzador; lee `zook.conf` (vía `readconf.py` / `zookconf.py`) y crea containers.
- `zookd2`: solo **enruta** por URL y host hacia los servicios HTTP.
- `zookfs`: sirve archivos estáticos y ejecuta scripts CGI.
- Cada servicio corre en su propio container y en su propia red virtual.

```text
navegador :8888
   │  iptables en la VM (/etc/rc.local)
   ▼
main :8080  zookd2  ──►  dynamic :8081  zookfs  ──►  /zoobar/index.cgi
                     └─►  static  :8081  zookfs
```

Los logs salen prefijados con el container (`main:`, `zookfs:`, …) y `debug.log()` ayuda a trazar.

---

# Containers LXC: el aislamiento de base

- Container **no privilegiado**: aunque dentro sea root, el proceso corre como usuario no privilegiado en el host.
- Aísla namespaces, llamadas al sistema y sistema de archivos; tiene IP y rootfs propios.
- Se almacenan en `~/.local/share/lxc`; el contenido de `~/lab` se copia a `/app`.

| Comando | Uso |
|---|---|
| `./zookld.py` | inicia los containers de `zook.conf` |
| `./zookps.py` | estado y procesos por container |
| `./zookstop.py` | detiene containers |
| `./zookclean.py` | elimina containers (reinicio limpio) |
| `lxc-attach -n main` | shell de root dentro de un container |

- Tomar `zookd` **no** permite invocar scripts ni escribir la base de otro container.

---

# zook.conf: la topología se declara

```ini
[main]
 cmd = zookd2
 dir = /app
 lxcbr = 0
 port = 8080
 http_svcs = dynamic,static

[dynamic]
 cmd = zookfs
 url = /zoobar/index\.cgi
 dir = /app
 lxcbr = 2
 port = 8081
```

- `lxcbr = N` conecta a `10.1.N.0/24`; cada container recibe la IP **`.4`**.
- Redes distintas obligan a pasar por el kernel del host → no hay spoofing entre redes.
- `http_svcs` lista servicios separados por coma; `url` es una expresión regular.
- Las redes separadas son la base para que el firewall por servicio sea efectivo.

---

# Arquitectura objetivo

| Servicio | `cmd` | Red | Rol | Puede hablar con |
|---|---|---|---|---|
| `main` | `zookd2` | 0 | ruteo HTTP | todos |
| `dynamic` | `zookfs` | 2 | `index.cgi` y lógica web | `auth`, `bank`, `profile` |
| `static` | `zookfs` | 3 | archivos estáticos | nadie |
| `auth` | `auth-server.py` | 4 | credenciales y tokens | nadie |
| `bank` | `bank-server.py` | 5 | saldos y transferencias | `auth` |
| `profile` | `profile-server.py` | 6 | sandbox de perfiles | `bank` |

- Cada servicio tiene **su copia** de la base: solo se le copian las tablas que necesita.
- La tabla anterior es el contrato que luego se implementa con `fwrule`.

---

# Ejercicio 1: entender zoobar antes de romperlo

- Crear dos cuentas, iniciar sesión y transferir zoobars desde el formulario.
- Probar perfil, balance y listado de transacciones de otro usuario.
- Leer el camino de una transferencia:

```text
transfer.html → index.cgi → transfer.py → bank.py → zoodb.py (Person/Transfer)
```

- Puntos clave para el resto del laboratorio:
  - `transfer.py` confía en el usuario de la sesión (`g.user`).
  - `auth.py` toca contraseñas y tokens; `bank.py` toca saldos.
  - Todo corre en el mismo proceso: un bug en cualquier script lo alcanza todo.
- No se entrega nada, pero sin este mapa la separación se diseña a ciegas.

---

# Ejercicio 2: separar `zookfs` en `dynamic` y `static`

```ini
http_svcs = dynamic,static

[dynamic]
 cmd = zookfs
 url = /zoobar/index\.cgi
 dir = /app
 lxcbr = 2
 port = 8081

[static]
 cmd = zookfs
 url = .*
 dir = /app
 lxcbr = 3
 port = 8081
```

- `dynamic` solo ejecuta `index.cgi`; `static` sirve todo lo demás y **no ejecuta nada**.
- El orden importa: `index.cgi` se evalúa primero; `.*` captura el resto.
- Ambos usan el mismo binario `zookfs`; cambia la **política**, no el código.
- Eliminar el container viejo: `./zookclean.py zookfs`; verificar con `make check-lab2`.

---

# Ejercicio 3: firewall entre servicios

```ini
# static
fwrule = -s main -j ACCEPT
fwrule = -j REJECT

# dynamic
fwrule = -s main -j ACCEPT
fwrule = -j REJECT
```

- `-s main` se traduce a la IP del container `main` al configurar la red.
- Las reglas se insertan **en el orden del archivo**: primero `ACCEPT`, al final `REJECT`.
- Así `static` no acepta paquetes de `dynamic` ni al revés, aunque ambos estén arriba.
- Verificar dentro del container: `lxc-attach -n static -- iptables -nvL INPUT`.
- Si se corta la comunicación, `./zookstop.py` + `./zookld.py` reinicia las reglas.

---

# La biblioteca RPC

- `zoobar/rpclib.py` define `RpcServer` y `RpcClient`; es el pegamento entre containers.
- El servidor declara métodos `rpc_<nombre>`; el cliente llama `call('<nombre>', args...)`.
- `run_fork(port)` escucha en TCP y bifurca un proceso por conexión.
- El cliente obtiene IP y puerto del servicio desde `zook.conf`.
- **No hay autenticación incorporada**: la identidad se agrega explícitamente.
- `self.caller` entrega el nombre del servicio llamador, derivado de la IP de origen.

```python
class EchoRpcServer(RpcServer):
    def rpc_echo(self, s):
        return s

if __name__ == '__main__':
    run_fork(int(sys.argv[1]))
```

---

# RPC en acción: el servicio `echo`

```python
# zoobar/echo.py (cliente dentro de dynamic)
c = RpcClient('echo')          # host/puerto resueltos desde zook.conf
return c.call('echo', request.get('s', ''))
```

```text
GET /zoobar/index.cgi/echo?s=hello
  → dynamic ejecuta echo.py
  → RPC al container echo :8081
  → EchoRpcServer.rpc_echo("hello")
  → respuesta "hello" renderizada como HTML
```

- Este patrón se replica para `auth`, `bank` y `profile`: **un servicio, un container**.
- Errores típicos: puerto equivocado, servicio caído o firewall que bloquea el origen.

---

# Parte 2: separar el login

- Hoy `Person` guarda perfil, saldo y **contraseña/token**: un bug en cualquier script roba todo.
- Objetivo: solo el servicio `auth` puede leer o escribir credenciales.
- Mover contraseñas y tokens a la base `Cred` en `/zoobar/db/cred`.
- `auth.py` se ejecuta dentro de `auth-server.py`, no en `dynamic`.
- `dynamic` conserva `Person` (perfil) y llama por RPC cuando necesita autenticar.
- Cada container recibe solo las tablas que usa: `dynamic` **nunca** ve `cred.db`.

---

# Ejercicio 4: interfaz e implementación de `auth`

| RPC | Firma | Consumidor |
|---|---|---|
| `login` | `login(user, pass) → token` | `dynamic` |
| `register` | `register(user, pass) → ok` | `dynamic` |
| `check_token` | `check_token(user, token) → bool` | `bank` |

1. Separar `Cred` de `Person`, todavía dentro de `dynamic`.
2. Crear fila en `Person` para cada usuario nuevo (perfil vacío).
3. Reemplazar llamadas directas a `auth.py` por funciones explícitas.
4. Mover esas funciones a `auth-server.py` y convertirlas en RPC reales.
5. Iniciar `auth` en su propia red y ajustar `zook.conf`.

```python
# zoobar/auth_client.py
def login(user, password):
    return RpcClient('auth').call('login', user, password)
```

---

# Ejercicio 5: firewall para `auth`

```ini
[auth]
 fwrule = -s dynamic -j ACCEPT
 fwrule = -s bank -j ACCEPT
 fwrule = -j REJECT
```

- `dynamic` debe autenticar usuarios → permitido.
- `bank` debe validar tokens en `transfer` → permitido.
- `static` y `profile` **no** pueden hablar con `auth`.
- En particular, `profile` no debe poder pedir tokens ajenos.
- Comprobar con `iptables -nvL INPUT` dentro de `auth` y repetir `make check-lab2`.

---

# Ejercicio 6: hashing y salting de contraseñas

```python
# registro
salt = os.urandom(16).hex()
password_hash = pbkdf2.PBKDF2(password, salt).hexread(32)

# login
candidate = pbkdf2.PBKDF2(password, stored_salt).hexread(32)
ok = hmac.compare_digest(candidate, stored_hash)
```

- `Cred` agrega columna `salt`; el hash vive en la columna `password` existente.
- Salt único por usuario → una rainbow table por salt, ataque inviable.
- PBKDF2 es **lento a propósito**; SHA-256/MD5 son demasiado rápidos para contraseñas.
- `os.urandom`, no `random.random` (no es criptográficamente seguro).
- Costo alto también habilita DoS: limitar el largo de la contraseña (Django usa 4 KB).

---

# Parte 3: separar el banco (Ejercicio 7)

- Hoy un bug en la aplicación permite robar zoobars **sin dejar rastro** en `Transfer`.
- Mover saldos a la base `Bank`; solo `bank` puede modificarla, junto con `Transfer`.
- `bank.py` se convierte en `bank-server.py` con RPC `transfer` y `balance`.
- `dynamic` usa stubs RPC en lugar de importar `bank.py`.
- La creación de cuenta necesita 10 zoobars iniciales: extender la interfaz.
- Al centralizar las escrituras, las transferencias quedan **registradas y serializadas**.

```python
class BankRpcServer(RpcServer):
    def rpc_balance(self, user): ...
    def rpc_transfer(self, sender, recipient, amount, token): ...
```

---

# Ejercicio 8: autenticar la transferencia

```python
def rpc_transfer(self, sender, recipient, amount, token):
    if not auth_client.check_token(sender, token):
        raise RpcError('token inválido')
    with db.transaction():
        self.debit(sender, amount)
        self.credit(recipient, amount)
        self.log_transfer(sender, recipient, amount)
```

- `g.user.token` viaja como argumento explícito desde `dynamic`.
- `bank` valida contra `auth`; **no** confía en el nombre de usuario por sí solo.
- Sin token, cualquiera podría emitir `transfer(victima, atacante, 1)`.
- Para el perfil, `bank` acepta una transferencia sin token **solo si `self.caller == 'profile'`**.
- `profile` restringe que el origen sea el dueño del perfil que se está viendo.

---

# Ejercicio 9: firewall para `bank`

```ini
[bank]
 fwrule = -s dynamic -j ACCEPT
 fwrule = -s profile -j ACCEPT
 fwrule = -j REJECT
```

- `dynamic`: transferencias y consultas de saldo de usuarios normales.
- `profile`: transferencia desde la cuenta del dueño cuando un visitante ejecuta su perfil.
- Nadie más escribe saldos: ni `static`, ni `auth`, ni el exterior.
- `bank` sí puede iniciar conexiones a `auth` para `check_token` (las `fwrule` filtran entrada).
- La regla de `profile` es una **capacidad acotada**, no un bypass general del token.

---

# Parte 4: sandbox de perfiles ejecutables

- Un perfil que empieza con `#!python` se ejecuta al visitarlo.
- La implementación inicial lo corre **en el proceso del servidor**: ejecución arbitraria.
- Solución: intérprete Python completo dentro de **WebAssembly**, vía `wasmtime`.
- Ventaja frente a containers: instanciar es liviano y no requiere privilegios.
- `/usr/local/share/python-3.12.0.wasm` contiene el intérprete.
- Los perfiles corren en un container dedicado `profile`, separado del resto.
- El sandbox aísla cada ejecución; el container aísla a todos los perfiles del sistema.

```bash
wasmtime run -- /usr/local/share/python-3.12.0.wasm
```

---

# Ejercicio 10: ejecutar el perfil en WebAssembly

```python
engine = wasmtime.Engine()
module = wasmtime.Module.from_file(engine, PY_WASM)
store  = wasmtime.Store(engine)
wasi   = wasmtime.WasiConfig()
wasi.argv = ['python', '-c', code]
wasi.stdout_file = out_path
linker = wasmtime.Linker(engine)
linker.define_wasi()
# linker.define(store, 'api', 'call', ...)  # host function api.call(...)
instance = linker.instantiate(store, module)
instance.exports(store)['_start'](store)
```

- `ProfileServer.rpc_run()` lee el perfil, valida `#!python` y lanza una instancia nueva.
- `ProfileAPIServer` corre en un proceso aparte y expone `get_visitor`, `get_owner`, `xfer`, etc.
- WASI arranca sin acceso al filesystem del host: solo los recursos que se declaren.
- Probar los cinco perfiles (`hello-user`, `visit-tracker`, `last-visits`, `xfer-tracker`, `granter`).
- Si falla, revisar `/tmp/html.out` con la salida HTML generada.

---

# Ejercicio 11: límite de 5 segundos

```python
cfg = wasmtime.Config()
cfg.epoch_interruption = True
engine = wasmtime.Engine(cfg)
store = wasmtime.Store(engine)
store.set_epoch_deadline(1)

def watchdog():
    time.sleep(5)
    engine.increment_epoch()          # dispara el trap

threading.Thread(target=watchdog, daemon=True).start()
```

- Un `while True` en un perfil consumiría CPU del servidor indefinidamente.
- Epoch interruption corta la ejecución dentro del sandbox, sin matar el proceso servidor.
- Alternativa: `consume_fuel` con un presupuesto de instrucciones.
- Capturar el trap y devolver un error acotado; limitar también tamaño de salida y memoria.
- El timeout es por ejecución: no se reutiliza el `Store` entre visitas.

---

# Ejercicio 12: firewall de `profile` y matriz final

```ini
[profile]
 fwrule = -s dynamic -j ACCEPT
 fwrule = -j REJECT
```

| Servicio | Acepta entrada de | Sale hacia |
|---|---|---|
| `static` | `main` | — |
| `dynamic` | `main` | `auth`, `bank`, `profile` |
| `auth` | `dynamic`, `bank` | — |
| `bank` | `dynamic`, `profile` | `auth` |
| `profile` | `dynamic` | `bank` |

- `profile` **no** puede hablar con `auth`: no obtiene tokens de otros usuarios.
- `profile` solo llega a `bank`, y `bank` valida que el llamador sea `profile`.
- Cada fila se traduce en reglas `ACCEPT` concretas y un `REJECT` final.

---

# Problemas típicos y cómo se resuelven (1/2)

| Problema | Causa | Solución |
|---|---|---|
| Permisos de archivos | `cred.db` o `bank.db` legibles por otro servicio, o ownership incorrecto tras copiar a `/app` | Copiar solo las tablas necesarias; dueño y modo `0600`; nunca dejar la DB en un directorio servido por `static` |
| Rutas de sockets | Cliente RPC con host/puerto fijo o `localhost`, que dentro del container es otro proceso | Resolver host y puerto desde `zook.conf`; el server escucha en `0.0.0.0:<port>`; no usar UNIX sockets entre containers |
| Reglas de firewall | `REJECT` antes de los `ACCEPT`, o reglas de una corrida anterior | Respetar el orden del archivo; reiniciar con `zookstop.py` + `zookld.py`; inspeccionar `iptables -nvL INPUT` |
| Identidad en `dbproxy` | Confiar en un campo `caller` enviado por el cliente | Derivar la identidad de la conexión (IP/puerto o credencial); aplicar ACL por servicio y tabla; validar token antes de escribir |

---

# Problemas típicos y cómo se resuelven (2/2)

| Problema | Causa | Solución |
|---|---|---|
| Compatibilidad de perfiles | Perfil sin `#!python`, imports no disponibles en WASI o ruta del `.wasm` incorrecta | Probar los cinco perfiles; usar solo la API provista; revisar `/tmp/html.out` y los logs del container `profile` |
| Errores de RPC | Firma distinta, excepción no capturada, servicio caído o firewall bloqueando | Contratos estables (`login`, `transfer`); capturar y loguear; verificar `zookps.py` y `make check-lab2` |
| Aislamiento insuficiente | Varios servicios en la misma red virtual, o `dynamic` aún abre `cred.db`/`bank.db` | Una red por servicio; separar tablas y código; no dar al sandbox más API de la necesaria |

- Regla general: si un servicio comprometido conserva acceso a un secreto o a una capacidad,
  la separación es solo cosmética.
- Depurar siempre de abajo hacia arriba: container arriba → RPC responde → firewall permite → lógica correcta.

---

# Preguntas de razonamiento

**1. Si cada container tiene su propia copia de la base, ¿por qué separar `Cred` de `Person`?**
→ Porque `dynamic` deja de recibir hashes y tokens. La separación de datos refuerza el mínimo privilegio:
un bug en la web no encuentra secretos que ni siquiera están en su copia.

**2. ¿Por qué `transfer` exige un token y no basta con la IP del llamador?**
→ La IP identifica un servicio, no a un usuario. El token liga la operación al usuario autenticado;
la IP solo se usa para políticas entre servicios (`self.caller`), que además es débil dentro de una misma red.

**3. ¿Por qué PBKDF2 con salt y no un SHA-256 simple?**
→ PBKDF2 es lento y encarece la fuerza bruta; el salt único por usuario invalida rainbow tables.
Un hash rápido permite probar millones de contraseñas por segundo.

**4. ¿Por qué `profile` no puede pedirle un token a `auth` para el dueño del perfil?**
→ Porque cualquier servicio podría hacer la misma petición y robar tokens.
En su lugar, `bank` autoriza una transferencia acotada cuando el llamador es `profile`,
y `profile` garantiza que la cuenta de origen sea la del dueño del perfil visitado.
