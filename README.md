# Posibles proyectos

## Proyectos propuestos por el video

Fuente: [20 Programming Projects That Will Make You A God At Coding — The Coding Gopher](https://www.youtube.com/watch?v=mXAwU_sKqg0).

El video organiza los 20 proyectos en cinco niveles de complejidad creciente. La siguiente lista resume los títulos y conceptos mostrados en pantalla; los enlaces llevan a una imagen representativa de cada proyecto.

### Nivel C: archivos, bytes y procesos

| # | Proyecto | Qué implementar | repo |
| --- | --- | --- | --- |
| 1 | [Compresor Huffman](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=42s) | Compresión sin pérdida mediante frecuencias de bytes, un árbol de prefijos y empaquetado de bits. | |
| 2 | [Motor de expresiones regulares](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=52s) | Reconocimiento de patrones; comparar backtracking con un autómata no determinista de Thompson. | [Repositorio](https://github.com/julianweitzman/motor-expresiones-regulares) |
| 3 | [Escáner de puertos](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=62s) | Explorar puertos con sockets no bloqueantes y `poll()`. | |
| 4 | [Shell Unix](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=82s) | Interpretar comandos, crear procesos con `fork` y `exec`, conectar pipes e implementar comandos internos como `cd`. | |

### Nivel B: redes y entrada/salida

| # | Proyecto | Qué implementar | repo |
| --- | --- | --- | --- |
| 5 | [Ping desde cero](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=112s) | Construir paquetes ICMP, calcular su checksum y medir el tiempo de ida y vuelta (RTT). | |
| 6 | [Servidor HTTP](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=132s) | Servir respuestas HTTP con conexiones persistentes (keep-alive) y medir el rendimiento. | |
| 7 | [Balanceador de carga](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=142s) | Crear un proxy de capa 7 con comprobaciones de salud y conmutación ante fallos. | |
| 8 | [Cliente BitTorrent](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=152s) | Leer Bencode, comunicarse con trackers y peers, descargar piezas en paralelo y verificarlas con SHA-1. | |

### Nivel A: memoria y almacenamiento

| # | Proyecto | Qué implementar | repo |
| --- | --- | --- | --- |
| 9 | [Asignador de memoria (`malloc`)](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=182s) | Gestionar un heap y arenas, y fusionar bloques libres adyacentes. | |
| 10 | [Mini Redis](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=192s) | Almacenar claves y valores en una tabla hash, gestionar TTL y admitir el protocolo RESP para usar `redis-cli`. | |
| 11 | [Motor de almacenamiento LSM-tree](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=212s) | Combinar un registro de escritura anticipada (WAL), una MemTable, SSTables y un filtro de Bloom. | |
| 12 | [Base de datos tipo SQLite](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=222s) | Almacenar datos en un B-tree con páginas de 4 KB y división de nodos al llenarse. | |

### Nivel S: gráficos, emulación y lenguajes

| # | Proyecto | Qué implementar | repo |
| --- | --- | --- | --- |
| 13 | [Ray tracer](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=252s) | Renderizar una escena calculando intersecciones entre rayos y esferas. | |
| 14 | [Emulador CHIP-8](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=262s) | Emular instrucciones, memoria, registros y una pantalla de 64 × 32 píxeles con dibujo XOR. | |
| 15 | [Intérprete de un lenguaje](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=272s) | Analizar expresiones con un parser Pratt, construir un árbol de sintaxis abstracta (AST) y evaluarlo. | |
| 16 | [Máquina virtual de bytecode y GC](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=282s) | Compilar el AST a instrucciones de una máquina de pila y añadir recolección de basura. | |

### Nivel S+: aislamiento y sistemas distribuidos

| # | Proyecto | Qué implementar | repo |
| --- | --- | --- | --- |
| 17 | [Contenedor](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=302s) | Aislar procesos mediante namespaces, un sistema de archivos raíz (rootfs) y cgroups. | |
| 18 | [Registro tipo Kafka](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=312s) | Construir un registro segmentado de solo anexado, con `mmap` y transferencia sin copias (zero-copy). | |
| 19 | [Motor de consenso Raft](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=322s) | Implementar el algoritmo de consenso Raft para coordinar un conjunto de nodos. | |
| 20 | [Agente de programación](https://www.youtube.com/watch?v=mXAwU_sKqg0&t=339s) | Conectar un modelo de lenguaje con un ciclo de herramientas, modificaciones de código, un entorno aislado y pruebas. | |

## Ideas de proyectos propios

- [ ] Un seudo-Obsidian, capaz de indexar los links y buscar archivos de forma eficiente. También tiene que tener soporte para tags.
- [ ] Desarrollar una TUI; posiblemente lo más cómodo sería que fuese para el seudo-Obsidian. Hay que ver si desarrollarlo con o sin bibliotecas, pero diría sin bibliotecas.
- [ ] Algún motor gráfico muy básico, capaz de renderizar figuras en 2D.

