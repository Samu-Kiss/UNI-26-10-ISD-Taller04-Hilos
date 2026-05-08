# Taller04

Repositorio del Taller 04 con dos ejercicios en Java: sockets TCP/UDP y concurrencia con hilos.

## Estructura

- `TCP_UDP/`: cliente/servidor TCP (puerto 6001) y cliente/servidor UDP (puerto 6000).
- `THREADS/`: simulacion de cajeras y clientes en version secuencial, con `Thread` y con `Runnable`.

## Requisitos

- Java (JDK) 8+.
- `make` (opcional, para usar los Makefiles incluidos). En Windows puedes usar Git Bash, MSYS2 o WSL.

## Compilar

### Con Makefile

Desde cada carpeta (`TCP_UDP` o `THREADS`):

```bash
make All
```

### Sin Makefile

```bash
javac -d bin *.java
```

## Ejecutar: THREADS

Desde `THREADS/` (tras compilar):

- Secuencial:

```bash
make secuencial
```

- Paralelo con `Thread`:

```bash
make thread
```

- Paralelo con `Runnable`:

```bash
make runnable
```

Sin `make`, puedes ejecutar directamente:

```bash
java -cp bin tallerThreads.Main
java -cp bin tallerThreads.MainThread
java -cp bin tallerThreads.MainRunnable
```

## Ejecutar: TCP/UDP

### TCP (puerto 6001)

1. En una terminal, inicia el servidor:

```bash
make run-tcp-server
```

2. En otra terminal, inicia el cliente (pasa el host):

```bash
make run-tcp-client ARGS=localhost
```

3. Escribe mensajes. Para terminar, escribe un mensaje que empiece con `fin`.

Sin `make`:

```bash
java -cp bin serTCPsocket
java -cp bin cliTCPsocket localhost
```

### UDP (puerto 6000)

1. En una terminal, inicia el servidor:

```bash
make run-udp-server
```

2. En otra terminal, inicia el cliente:

```bash
make run-udp-client ARGS=localhost
```

3. Escribe mensajes. Para terminar, escribe un mensaje que empiece con `fin`.

Sin `make`:

```bash
java -cp bin serUDPsocket
java -cp bin cliUDPsocket localhost
```

## Notas

- Los ejemplos TCP/UDP son didacticos y manejan una conexion simple.
- Los tiempos de los productos en `THREADS` representan segundos de procesamiento por item.

