# Taller 4 — Programación 1 (Java)

**Modificadores de acceso · Declaración y creación de objetos · Acceso a datos y métodos**

## 1. Datos del laboratorio

| Campo | Detalle |
| --- | --- |
| Materia | Programación 1 |
| Taller | #4 |
| Temas | 2.6 Modificadores de acceso a los miembros de una clase · 2.7 Declaración y creación de un objeto · 2.8 Acceso a datos y métodos |
| Modalidad | Grupos de 2 (un solo repositorio por equipo) |
| Tecnología | Java (JDK 17 o superior) |
| Duración | Al menos 60 minutos de trabajo real |
| Repositorio plantilla | https://github.com/SarmientoEdu/Taller4-java (público, rama `main`) |
| Entrega | Pull Request desde su rama hacia `SarmientoEdu/Taller4-java` (el PR **nunca** se fusiona) |
| Calificación | Sobre 100 (ver rúbrica). El chequeo automático falla si la nota es menor a 60 |

## 2. Objetivos

Al terminar el taller usted podrá:

1. Proteger los atributos de una clase con `private` y dar acceso controlado con métodos `public` (métodos de seguridad).
2. Distinguir y aplicar los niveles de acceso `public`, `protected`, visibilidad de paquete (sin modificador) y `private`.
3. Declarar y crear objetos con `new`, usando constructores sobrecargados.
4. Acceder a datos y métodos de un objeto con el operador punto, y pasar objetos como parámetros (por referencia).
5. Trabajar con Git y GitHub: fork, rama, commits por ejercicio y Pull Request.

## 3. Requisitos previos

Usted debe dominar lo visto en clase: **2.4** (construcción de clases y objetos: definición de una clase, miembros, declaración de atributos) y **2.5** (métodos: declaración, paso de parámetros por valor y por referencia, tipo de retorno, constructor, sobrecarga y métodos de seguridad). También necesita `if / else`, ciclo `for` y operadores aritméticos y lógicos.

Instalación en su computadora:

- **JDK 17 o superior** (el comando `javac -version` debe funcionar). No hace falta instalar nada más: el autograde también está escrito en Java.
- **Git** (`git --version`).
- Una cuenta de **GitHub** por integrante.
- Cualquier editor o IDE (VS Code, NetBeans, IntelliJ, BlueJ no recomendado por los paquetes). Todo se puede compilar desde la terminal.

## 4. Qué NO deben usar

El taller solo usa lo que ya vimos. **No use** (el autograde lo detecta y lo reporta como indicio):

- `static` en sus clases (excepto en la línea `public static void main` de `Main`).
- Arreglos (`int[]`, `new int[5]`…) ni colecciones (`ArrayList`, `List`, `Map`…) ni `import java.util...`.
- Herencia e interfaces (`extends`, `implements`, `abstract`, `super`, `instanceof`), `enum`, `record`.
- `try / catch / throw`, lambdas (`->`), referencias a método (`::`), `var`, anotaciones (`@Override`…), `Math.*`.
- Leer archivos, usar red, hilos o reflexión.
- Escribir a mano los datos o resultados (esto se detecta: el autograde corre su programa con **16 semillas** distintas).

**Lo que está GUIADO (viene hecho, aunque todavía no lo vemos):**

- Los paquetes `modelo` y `app` (líneas `package` e `import modelo.*;` ya escritas).
- `Contexto.java` y `Escenario.java` (usan `static`, arreglos, archivos y `switch`). **No los modifique ni copie su estilo**: solo llámelos.
- `Contexto.semilla(args)`, `Contexto.imprimirCabecera(semilla)` y `Contexto.dinero(valor)` (convierte un `double` a texto con 2 decimales y punto).

## 5. Paso a paso con Git y GitHub

Todos estos pasos se hacen desde una terminal (Git Bash en Windows). Reemplace `SU-USUARIO` por el usuario de GitHub de **quien sube el trabajo** (un integrante sube; el otro puede colaborar en la misma computadora o compartir la pantalla).

### 5.1 Fork

1. Entre a https://github.com/SarmientoEdu/Taller4-java e inicie sesión.
2. Botón **Fork** (arriba a la derecha) → **Create fork**. Quedará en `https://github.com/SU-USUARIO/Taller4-java`.

### 5.2 Habilitar Actions en su fork

1. En **su fork** abra la pestaña **Actions**.
2. Pulse **I understand my workflows, go ahead and enable them**.

### 5.3 Clonar

```
git clone https://github.com/SU-USUARIO/Taller4-java.git
cd Taller4-java
```

### 5.4 Configurar su identidad (obligatorio, con su nombre real)

```
git config user.name "Nombre Apellido"
git config user.email "su-correo@ejemplo.com"
```

El nombre debe tener **al menos dos palabras** (nombre y apellido). El autograde revisa que la identidad esté configurada.

### 5.5 Crear la rama de trabajo

Formato: `taller4-apellido-nombre`, todo en minúsculas y sin tildes (use el apellido y nombre del integrante que sube el trabajo).

```
git checkout -b taller4-sarmiento-carlos
```

### 5.6 Completar `identidad.txt`

Abra `identidad.txt` y complete **todos** los campos (sin tildes). De la cédula escriba solo los **últimos 3 dígitos** (ej.: `8-123-456` → `456`). **La semilla del taller sale de la cédula del integrante 1**: ella cambia todos los datos de su programa.

### 5.7 Commits: uno por ejercicio, con prefijo

Cada vez que termine un ejercicio haga un commit cuyo mensaje empiece por el prefijo del ejercicio:

```
git add -A
git commit -m "EJ1: clase Titular con atributos privados y setEdad"
```

Prefijos: `EJ1:` `EJ2:` `EJ3:` `EJ4:` (en ese orden de trabajo). Haga commits reales mientras trabaja; el autograde revisa que haya **al menos 4 commits** y que pasen **al menos 25 minutos** entre el primero y el último.

### 5.8 Subir la rama (push)

```
git push -u origin taller4-sarmiento-carlos
```

### 5.9 Abrir el Pull Request hacia el repositorio del profesor

1. En su fork aparecerá el aviso **Compare & pull request**; púlselo (o vaya a **Pull requests → New pull request**).
2. Verifique: **base repository** = `SarmientoEdu/Taller4-java`, **base** = `main`; **head repository** = su fork, **compare** = su rama.
3. Título: `Taller 4 - Apellido1 / Apellido2`. **Create pull request**.
4. **No lo fusione.** El PR solo sirve para entregar y calificar.
5. Si después corrige algo, haga commit y `git push` de nuevo: el PR se actualiza solo.

## 6. Cómo probar su programa

```
./compilar_y_ejecutar.sh          (Windows: compilar_y_ejecutar.bat)
./compilar_y_ejecutar.sh 123      (prueba con la semilla 123)
```

Sin número usa los 3 últimos dígitos de la cédula de `identidad.txt`. Para calificar con el autograde en su computadora:

```
java autograde.java
```

(Corra siempre desde la carpeta raíz del repositorio.)

## 7. Ejercicios

Los archivos tienen comentarios con zonas `TODO`. Los **tipos y nombres deben ser exactamente los indicados** (el autograde los verifica con reflexión). Todos los métodos son de instancia (no `static`).

### EJ1 — Clase `Titular` (`src/modelo/Titular.java`) · 15 min

| Miembro | Visibilidad | Descripción |
| --- | --- | --- |
| `String nombre`, `String apellido`, `int edad` | `private` | Atributos |
| `Titular(String nombre, String apellido, int edad)` | `public` | Constructor |
| `getNombre()`, `getApellido()`, `getEdad()` | `public` | Getters |
| `String getNombreCompleto()` | `public` | `"Maria Gonzalez"` (nombre, espacio, apellido) |
| `boolean setEdad(int nuevaEdad)` | `public` | **Método de seguridad:** acepta de **18 a 100** (inclusive); si es válida la guarda y devuelve `true`; si no, no cambia nada y devuelve `false` |
| `boolean esJubilado()` | `public` | `true` si `edad >= 60` |

Cuando termine: `git commit -m "EJ1: ..."`.

### EJ2 — Clase `CuentaAhorro` (`src/modelo/CuentaAhorro.java`) · 20 min

| Miembro | Visibilidad | Descripción |
| --- | --- | --- |
| `int numero`, `double saldo`, `Titular titular`, `int movimientos` | `private` | Atributos |
| `CuentaAhorro(int numero, Titular titular)` | `public` | Saldo 0, movimientos 0 |
| `CuentaAhorro(int numero, Titular titular, double saldoInicial)` | `public` | Saldo = `saldoInicial`, movimientos 0 (**sobrecarga**) |
| `getNumero()`, `getSaldo()`, `getTitular()`, `getMovimientos()` | `public` | Getters |
| `boolean validarMonto(double monto)` | **sin modificador** (paquete) | `true` solo si `0 < monto <= 10000` |
| `double calcularComision(double monto)` | `protected` | Ver fórmula |
| `boolean depositar(double monto)` | `public` | Ver reglas |
| `boolean retirar(double monto)` | `public` | Ver reglas |
| `boolean transferir(CuentaAhorro destino, double monto)` | `public` | Ver reglas |
| `String estado()` | `public` | Texto del estado de la cuenta |

**Fórmula de la comisión** (se evalúa en este orden):

1. Si el titular es jubilado → `0.0`.
2. Si no, y `monto > 500` → `monto * 0.01`.
3. Si no, y `monto > 100` → `0.50`.
4. En cualquier otro caso → `0.25`.

**Reglas:**

- `depositar`: si `validarMonto` falla → `false` (no cambia nada). Si no: suma al saldo, `movimientos++` y `true`.
- `retirar`: si `validarMonto` falla → `false`. Calcule `total = monto + calcularComision(monto)`. Si `total > saldo` → `false` (no cambia nada). Si no: resta `total`, `movimientos++` y `true`.
- `transferir`: retira `monto` de **esta** cuenta (con su comisión). Si el retiro falla → `false`. Si funciona, deposita `monto` en `destino` y devuelve `true`. (Observe que `destino` es un objeto: se pasa su referencia y el original cambia.)
- `estado()` devuelve (el dinero con `Contexto.dinero(...)`):

```
Cuenta 587763 | titular=Maria Perez | saldo=8248.59 | movimientos=0
```

> **Tema 2.6:** `validarMonto` (paquete) y `calcularComision` (`protected`) **no son públicos**: `Main`, que está en otro paquete, no podrá llamarlos. Si lo intenta verá el error de compilación `... is not public` / `has protected access`. Pruébelo un momento y bórrelo: es la mejor forma de entender los modificadores.

Cuando termine: `git commit -m "EJ2: ..."`.

### EJ3 — Clase `Banco` (`src/modelo/Banco.java`) · 10 min

| Miembro | Visibilidad | Descripción |
| --- | --- | --- |
| `CuentaAhorro cuenta1`, `CuentaAhorro cuenta2` | `private` | Atributos |
| `Banco(CuentaAhorro cuenta1, CuentaAhorro cuenta2)` | `public` | Constructor |
| `double totalDepositos()` | `public` | Suma de saldos |
| `CuentaAhorro cuentaMayorSaldo()` | `public` | La de mayor saldo; si `cuenta1.getSaldo() >= cuenta2.getSaldo()` devuelve `cuenta1`, si no `cuenta2` (devuelve **la misma** cuenta, no una copia) |
| `double comisionEstimada(CuentaAhorro cuenta, double monto)` | `public` | Devuelve `cuenta.calcularComision(monto)`. Compila porque `Banco` está en el **mismo paquete** que `CuentaAhorro` |
| `int totalMovimientos()` | `public` | Movimientos de `cuenta1` + `cuenta2` |

Cuando termine: `git commit -m "EJ3: ..."`.

### EJ4 — Programa principal (`src/app/Main.java`) · 20 min

No escriba datos a mano: todo sale de `Escenario` con la `semilla` (lea los comentarios de `Escenario.java`). Ya vienen escritas las dos primeras líneas (`Contexto.semilla` y `Contexto.imprimirCabecera`): **no las cambie**.

La salida debe ser **idéntica** (mayúsculas, espacios, barras `|`, dos puntos) a estos formatos. El dinero siempre con `Contexto.dinero(...)` (2 decimales; se acepta ±0.01).

**PARTE 1 — Titulares**

- Cree `t1 = new Titular(Escenario.nombre(semilla, 1), Escenario.apellido(semilla, 1), Escenario.edad(semilla, 1))` y `t2` con el 2.
- Imprima, y luego intente cambiar cada edad con `setEdad(Escenario.edadNueva(semilla, k))`.

```
== PARTE 1: TITULARES ==
Titular 1: <nombreCompleto> | edad=<edad> | jubilado=<SI|NO>
Titular 2: <nombreCompleto> | edad=<edad> | jubilado=<SI|NO>
Cambio de edad titular 1 a <edadNueva>: <ACEPTADO|RECHAZADO> | edad=<edad actual>
Cambio de edad titular 2 a <edadNueva>: <ACEPTADO|RECHAZADO> | edad=<edad actual>
Jubilados tras el cambio: <0, 1 o 2>
```

**PARTE 2 — Cuentas**

- Cuenta 1: `new CuentaAhorro(Escenario.numeroCuenta(semilla, 1), t1, Escenario.saldoInicial(semilla, 1))` (constructor de 3 parámetros).
- Cuenta 2: `new CuentaAhorro(Escenario.numeroCuenta(semilla, 2), t2)` (constructor de 2 parámetros) y luego `depositar(Escenario.saldoInicial(semilla, 2))` (queda con `movimientos=1`).
- El titular k va con la cuenta k.

```
== PARTE 2: CUENTAS ==
<estado() de la cuenta 1>
<estado() de la cuenta 2>
```

**PARTE 3 — Operaciones** (ciclo `for` con `i` de 1 a 6)

- Cuenta: `Escenario.cuentaOp(semilla, i)` (1 o 2). Tipo: `Escenario.tipoOp(semilla, i)` (1 = depósito, 2 = retiro). Monto: `Escenario.montoOp(semilla, i)` (algunos son inválidos a propósito).
- Imprima el saldo **después** de intentar la operación.

```
== PARTE 3: OPERACIONES ==
Op <i> <DEPOSITO|RETIRO> <monto> cuenta <numero>: <OK|RECHAZADO> | saldo=<saldo>
```

**PARTE 4 — Transferencia**

- Origen: `Escenario.cuentaOrigen(semilla)` (1 o 2); el destino es la otra. Monto: `Escenario.montoTransferencia(semilla)`.

```
== PARTE 4: TRANSFERENCIA ==
Transferencia de <numeroOrigen> a <numeroDestino> por <monto>: <OK|RECHAZADA>
Origen: saldo=<saldo origen> | Destino: saldo=<saldo destino>
```

**PARTE 5 — Banco**

- `Banco banco = new Banco(cuenta1, cuenta2)`; `mayor = banco.cuentaMayorSaldo()`; monto de consulta: `Escenario.montoComision(semilla)`.

```
== PARTE 5: BANCO ==
Total depositos: <totalDepositos>
Cuenta con mayor saldo: <numero de la cuenta mayor>
Comision estimada cuenta <numero de la mayor> por <montoComision>: <comisionEstimada>
Movimientos totales: <totalMovimientos>
```

**Ejemplo completo con la semilla 123** (compruebe con `./compilar_y_ejecutar.sh 123`; la línea `Control:` muestra los apellidos de `identidad.txt`):

```
=== BANCO ISTMENO | Taller 4 ===
Control: <apellido1> / <apellido2> | semilla=123
== PARTE 1: TITULARES ==
Titular 1: Luis Villarreal | edad=43 | jubilado=NO
Titular 2: Miguel Samaniego | edad=48 | jubilado=NO
Cambio de edad titular 1 a 108: RECHAZADO | edad=43
Cambio de edad titular 2 a 26: ACEPTADO | edad=26
Jubilados tras el cambio: 0
== PARTE 2: CUENTAS ==
Cuenta 387429 | titular=Luis Villarreal | saldo=1478.40 | movimientos=0
Cuenta 410721 | titular=Miguel Samaniego | saldo=5090.39 | movimientos=1
== PARTE 3: OPERACIONES ==
Op 1 DEPOSITO 11702.98 cuenta 410721: RECHAZADO | saldo=5090.39
Op 2 DEPOSITO 10935.90 cuenta 387429: RECHAZADO | saldo=1478.40
Op 3 RETIRO 1668.82 cuenta 387429: RECHAZADO | saldo=1478.40
Op 4 RETIRO 2565.27 cuenta 410721: OK | saldo=2499.47
Op 5 RETIRO 798.19 cuenta 410721: OK | saldo=1693.30
Op 6 DEPOSITO 318.04 cuenta 410721: OK | saldo=2011.34
== PARTE 4: TRANSFERENCIA ==
Transferencia de 387429 a 410721 por 389.98: OK
Origen: saldo=1087.92 | Destino: saldo=2401.32
== PARTE 5: BANCO ==
Total depositos: 3489.24
Cuenta con mayor saldo: 410721
Comision estimada cuenta 410721 por 1338.13: 13.38
Movimientos totales: 6
```

Pista: Main solo puede usar lo `public`. Cuando tenga `Main`, haga `git commit -m "EJ4: ..."`, luego el push y el Pull Request (pasos 5.8 y 5.9).

## 8. Rúbrica (100 puntos)

| Componente | Puntos | Cómo se mide |
| --- | --- | --- |
| **Salida correcta** | 50 | Su programa se ejecuta con 16 semillas (15 fijas + la suya). Cada parte vale: Titulares 8, Cuentas 8, Operaciones 16, Transferencia 9, Banco 9. Cada parte da su puntaje proporcional a las semillas en que coincide (dinero con ±0.01) |
| **Estructura pedida** | 30 | EJ1 Titular 8 · EJ2 CuentaAhorro 14 · EJ3 Banco 5 · EJ4 Main 3 (atributos `private`, constructores, `validarMonto` de paquete, `calcularComision` `protected`, firmas exactas, uso de `new`) |
| **Git** | 20 | Rama `taller4-apellido-nombre` (4) · commits con prefijo `EJ1:`…`EJ4:` (3 c/u = 12) · identidad con nombre y apellido y correo válido (4) |

La **observación de plagio** no resta puntos por sí sola: es un aviso para el profesor (ver sección 10).

## 9. Cómo leer el autograde

- **En GitHub:** en su Pull Request, pestaña **Checks** → **Autograde Taller 4** → **Summary**. Allí está la nota, el desglose, qué falló (esperado vs. obtenido) y la observación de plagio. También se sube el archivo `resultado_autograde.json` como *artifact*. Si es la primera vez que usa GitHub, el profesor puede tener que aprobar la ejecución.
- **En su computadora:** `java autograde.java` imprime lo mismo y crea `resultado_autograde.json` (Git lo ignora).
- La marca roja ❌ significa nota **menor a 60**; puede corregir y hacer `git push` otra vez.
- Una parte con `semilla N: esperado: [...] obtenido: [...]` muestra la primera línea que no coincide; compare espacios, mayúsculas y decimales.
- Si el error es de compilación, aparece el mensaje del compilador con el archivo y la línea.
- El autograde **no guarda nada en servidores** y no usa claves.

## 10. Integridad académica

- El trabajo es **del equipo**. Puede consultar sus apuntes y preguntar al profesor; **no** copie código de otro equipo, de internet ni de herramientas de IA.
- Cada equipo tiene datos distintos (semilla); resultados escritos a mano o copiados no sobreviven a las otras semillas.
- El autograde genera una **observación de plagio** (NINGUNA / BAJA / MEDIA / ALTA) con banderas: estructuras o funciones no vistas, datos escritos a mano (*hardcode*), pocos commits o muy juntos (mínimo 25 minutos entre el primero y el último), más de un autor, detalles de control ausentes en `identidad.txt`, y archivos oficiales modificados (`autograde.java`, `autograde.yml`, `Contexto.java`, `Escenario.java`).
- **Son indicios, no pruebas.** Si su trabajo es honesto no tiene nada que temer: el profesor revisará los casos y puede pedir una **defensa oral** (explicar su código y modificarlo en vivo).
- Si dos integrantes hacen commits desde computadoras distintas aparece la bandera de varios autores; es normal si son los dos integrantes del equipo.
- Cada integrante debe poder explicar **todo** el código.

## 11. Solución de problemas

| Problema | Causa probable y solución |
| --- | --- |
| `javac` no se reconoce | Instalaste solo el JRE o no está en el PATH. Instale un JDK 17+ y reabra la terminal |
| `package modelo does not exist` | Compile con el script o con `javac -d out src/modelo/*.java src/app/*.java` desde la raíz |
| `is not public in ...; cannot be accessed from outside package` | Está llamando desde `Main` a algo que no es `public` (`validarMonto`, `calcularComision`). Es lo esperado: use el método público |
| La salida tiene `12,34` en vez de `12.34` | Use `Contexto.dinero(valor)` para todo el dinero |
| Salen tildes o `?` raros | Escriba los textos sin tildes, tal como están los formatos |
| El autograde dice `CONTROL_AUSENTE` | Complete **todos** los campos de `identidad.txt` (3 dígitos en las cédulas) |
| Rama no reconocida | Use `taller4-apellido-nombre`, minúsculas, sin tildes ni espacios |
| `git push` pide usuario y contraseña | Use un *Personal Access Token* o inicie sesión con GitHub CLI (`gh auth login`) |
| `Author identity unknown` | Falta el paso 5.4 (`git config user.name` / `user.email`) |
| Mi PR no muestra el chequeo | Espere unos minutos; si dice *awaiting approval*, avise al profesor. Verifique que su rama tenga el archivo `.github/workflows/autograde.yml` |
| El PR dice que hay conflictos | No fusione nada; avise al profesor. No toque archivos oficiales |
| Ya hice commits con mensaje equivocado | `git commit --amend -m "EJ2: ..."` si es el último (y `git push --force-with-lease` a su propia rama) |
| `java autograde.java` falla con error de versión | Necesita JDK 17 o superior |
