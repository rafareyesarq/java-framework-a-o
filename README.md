# java-framework-a-o

> Primero el valor, después el diagrama.

Un pequeño marco en Java para ejecutar comandos de distintos tipos (Java, Python, SQL, shell, archivos) con la misma interfaz de entrada, ejecución y salida. Es material de estudio y forma parte de la [Ruta de programador a arquitecto](https://github.com/rafareyesarq/ruta-de-programador-a-arquitecto).

## El problema

Un proceso de negocio puede necesitar correr un script de Python, una consulta SQL o un comando del sistema. Si cada uno se invoca a su manera, el código que orquesta el proceso se llena de casos especiales.

## Cómo funciona

| Paquete | Qué hace |
| --- | --- |
| `command` | `Command` es el contrato común (`init`, `exec`, `hold`, `stop`, `log`…). `ExecJava`, `ExecPython`, `ExecSQL`, `ExecShell` y `ExecFile` lo implementan (patrón *Command*). |
| `input` | De dónde llegan los datos del comando. |
| `output` | A dónde va el resultado. |
| `lib/` | Jython 2.7.2, para ejecutar Python desde Java. |

## Uso

Requiere Java 8 o superior.

```bash
javac -cp lib/jython-standalone-2.7.2.jar -d out $(find src -name "*.java")
```

> **Estado:** hoy no compila. `command/Demo.java` usa una variable `f` que no está declarada.

## Decisiones y trade-offs

- **Una sola interfaz para todo:** quien orquesta no necesita saber qué tipo de comando corre. El costo es que la interfaz crece para cubrir a todos (no todos usan `hold` o `debug`).
- **Jython para Python:** corre dentro de la JVM, pero solo admite Python 2.7, que ya no tiene soporte.
- **Ejecutar shell y SQL desde un programa** exige validar bien la entrada para no abrir huecos de seguridad.

## Licencia

Pendiente de definir.

---

Hecho por [Rafael Reyes](https://github.com/rafareyesarq), arquitecto empresarial.
