<a id="es"></a>
**ES** | [EN](#en)

# Philosophers

Simulación del problema de los filósofos comensales con hilos. Varios filósofos se sientan a una mesa redonda y necesitan dos tenedores para comer, pero solo hay uno por persona. Si alguno pasa demasiado tiempo sin comer, muere y la simulación termina. Es un proyecto de 42.

Nota: 100/100

## Tecnologías

- C, compilado con `clang` y `-Wall -Wextra -Werror`
- Hilos y mutex de POSIX (`pthread`)
- Make

[Ejemplo](#es-example) · [Inicio rápido](#es-start) · [Cómo funciona](#es-how) · [Conceptos nuevos](#es-concepts) · [Estructura](#es-structure)

<a id="es-example"></a>
## Ejemplo

Cuatro filósofos que mueren si pasan 310 ms sin comer, tardan 200 ms en comer y duermen 100 ms. No da tiempo a que todos coman, así que uno muere:

```bash
./philo 4 310 200 100
```

```console
0 1 has taken a fork
0 1 has taken a fork
0 1 is eating
0 3 has taken a fork
0 3 has taken a fork
0 3 is eating
200 1 is sleeping
200 3 is sleeping
...
300 1 is thinking
300 3 is thinking
311 3 has died
```

Cada línea muestra los milisegundos desde el inicio, el número del filósofo y lo que hace.

<a id="es-start"></a>
## Inicio rápido

Hacen falta `clang` y `make`.

```bash
git clone https://github.com/Kenobiiii/Philosopher.git && cd Philosopher
```

```bash
make
```

Los argumentos van en este orden, con los tiempos en milisegundos:

```
./philo filósofos tiempo_hasta_morir tiempo_comiendo tiempo_durmiendo [comidas]
```

Admite de 1 a 200 filósofos y tiempos de 60 ms o más. El último argumento es opcional: el programa termina cuando todos han comido ese número de veces.

```bash
./philo 5 800 200 200 7
```

Sin ese argumento, y si nadie muere, la simulación no acaba. Se para con `Ctrl+C`.

```bash
./philo 5 800 200 200
```

Borrar el ejecutable y los archivos compilados:

```bash
make fclean
```

<a id="es-how"></a>
## Cómo funciona

```mermaid
flowchart LR
    A[Pensar] --> B[Coger dos tenedores]
    B --> C[Comer]
    C --> D[Soltar los tenedores]
    D --> E[Dormir]
    E --> A
```

Cada filósofo es un hilo que repite ese ciclo. Cada tenedor es un mutex, así que dos vecinos no pueden usar el mismo a la vez.

Otro hilo vigila a todos los filósofos. Si uno supera el tiempo sin comer, anuncia su muerte y avisa a los demás para que paren. Si se ha indicado un número de comidas, un hilo más comprueba cuándo han terminado todos.

Con un solo filósofo hay un solo tenedor, así que no puede comer y muere.

<a id="es-concepts"></a>
### Conceptos nuevos

**Hilos.** Un hilo es una línea de ejecución dentro de un programa. Todos los hilos comparten la memoria y avanzan a la vez, así que el orden en que se ejecutan no está garantizado.

**Mutex.** Es un cerrojo que solo puede tener un hilo a la vez. Si otro lo pide, espera a que quede libre. Aquí se usa para los tenedores y para proteger los datos compartidos.

**Carrera de datos.** Ocurre cuando un hilo lee un dato mientras otro lo escribe. Para evitarlo, el estado de cada filósofo solo se consulta con su mutex cerrado:

```c
pthread_mutex_lock(&philo->mut_state);
state = philo->state;
pthread_mutex_unlock(&philo->mut_state);
```

**Interbloqueo.** Si todos cogen a la vez el tenedor de su izquierda, todos esperan el de la derecha y nadie avanza. Para evitarlo, los filósofos pares empiezan por el derecho y los impares por el izquierdo. Además, los pares esperan un poco antes de la primera comida.

**Esperas precisas.** `usleep` puede tardar más de lo pedido, y unos milisegundos de retraso bastan para que muera un filósofo. Por eso la espera se divide en pausas de 100 microsegundos y se mira el reloj después de cada una:

```c
while ((get_time() - start) < sleep_time)
    usleep(100);
```

<a id="es-structure"></a>
## Estructura

```
Makefile
src/
  main.c                    arranque, espera de los hilos y limpieza
  args.c                    comprobación de los argumentos
  init_data.c               creación de filósofos, tenedores e hilos
  rutine.c                  ciclo de cada filósofo
  eat.c sleep.c think.c     acciones del ciclo
  monit.c                   hilos que vigilan muertes y comidas
  gets.c utils.c            acceso protegido a los datos y esperas
  time.c                    hora actual en milisegundos
```

<a id="en"></a>
[ES](#es) | **EN**

# Philosophers

A simulation of the dining philosophers problem using threads. Several philosophers sit at a round table and need two forks to eat, but there is only one per person. If any of them goes too long without eating, they die and the simulation ends. It is a 42 project.

Grade: 100/100

## Technologies

- C, built with `clang` and `-Wall -Wextra -Werror`
- POSIX threads and mutexes (`pthread`)
- Make

[Example](#en-example) · [Quick start](#en-start) · [How it works](#en-how) · [New concepts](#en-concepts) · [Structure](#en-structure)

<a id="en-example"></a>
## Example

Four philosophers who die after 310 ms without eating, take 200 ms to eat and sleep for 100 ms. There is not enough time for everyone to eat, so one of them dies:

```bash
./philo 4 310 200 100
```

```console
0 1 has taken a fork
0 1 has taken a fork
0 1 is eating
0 3 has taken a fork
0 3 has taken a fork
0 3 is eating
200 1 is sleeping
200 3 is sleeping
...
300 1 is thinking
300 3 is thinking
311 3 has died
```

Each line shows the milliseconds since the start, the philosopher's number and what they are doing.

<a id="en-start"></a>
## Quick start

You need `clang` and `make`.

```bash
git clone https://github.com/Kenobiiii/Philosopher.git && cd Philosopher
```

```bash
make
```

The arguments go in this order, with times in milliseconds:

```
./philo philosophers time_to_die time_to_eat time_to_sleep [meals]
```

It accepts 1 to 200 philosophers and times of 60 ms or more. The last argument is optional: the program ends when everyone has eaten that many times.

```bash
./philo 5 800 200 200 7
```

Without that argument, and if nobody dies, the simulation does not end. Stop it with `Ctrl+C`.

```bash
./philo 5 800 200 200
```

Delete the executable and the compiled files:

```bash
make fclean
```

<a id="en-how"></a>
## How it works

```mermaid
flowchart LR
    A[Think] --> B[Take two forks]
    B --> C[Eat]
    C --> D[Put the forks down]
    D --> E[Sleep]
    E --> A
```

Each philosopher is a thread that repeats that cycle. Each fork is a mutex, so two neighbours cannot use the same one at once.

Another thread watches all the philosophers. If one goes over the time without eating, it announces the death and tells the others to stop. If a number of meals was given, one more thread checks when everyone has finished.

With a single philosopher there is a single fork, so they cannot eat and they die.

<a id="en-concepts"></a>
### New concepts

**Threads.** A thread is a line of execution inside a program. All threads share memory and move forward at the same time, so the order in which they run is not guaranteed.

**Mutex.** A lock that only one thread can hold at a time. If another one asks for it, it waits until it is free. Here it is used for the forks and to protect shared data.

**Data race.** It happens when one thread reads a value while another is writing it. To avoid it, each philosopher's state is only read with its mutex locked:

```c
pthread_mutex_lock(&philo->mut_state);
state = philo->state;
pthread_mutex_unlock(&philo->mut_state);
```

**Deadlock.** If everyone takes the fork on their left at the same time, they all wait for the one on the right and nobody moves. To avoid it, even philosophers start with the right fork and odd ones with the left. Even ones also wait a little before their first meal.

**Precise waits.** `usleep` can take longer than requested, and a few milliseconds of delay are enough for a philosopher to die. That is why the wait is split into pauses of 100 microseconds, checking the clock after each one:

```c
while ((get_time() - start) < sleep_time)
    usleep(100);
```

<a id="en-structure"></a>
## Structure

```
Makefile
src/
  main.c                    startup, waiting for the threads and cleanup
  args.c                    argument checks
  init_data.c               creation of philosophers, forks and threads
  rutine.c                  cycle of each philosopher
  eat.c sleep.c think.c     actions of the cycle
  monit.c                   threads that watch deaths and meals
  gets.c utils.c            protected access to the data and waits
  time.c                    current time in milliseconds
```
