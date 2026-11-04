#  Requerimientos del Sistema - Tetris Elemental

## 1. Requerimientos Funcionales (RF)

| Nro | Descripción | Usuario Funcional | Email |
| :--- | :--- | :--- | :--- |
| **RF-01** | El sistema debe permitir iniciar partidas en modo Solitario o Multijugador Local 1v1 en simultáneo, además de navegar hacia el ranking y salir de manera controlada. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-02** | El sistema debe gestionar el control por teclado independiente para ambos jugadores (Teclas de flecha para P1 y WASD para P2) para rotar, mover y acelerar la caída. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-03** | El sistema debe generar aleatoriamente piezas elementales especiales (Fuego para destruir áreas y Hielo para congelar/ralentizar el tablero). | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-04** | El sistema debe aplicar gravedad en cascada: al limpiar una línea, los bloques superiores descienden automáticamente rellenando los huecos vacíos. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-05** | El sistema debe enviar líneas de castigo (basura) al tablero del oponente de forma automática cuando se complete un Tetris (4 líneas simultáneas). | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-06** | El sistema debe implementar el patrón de diseño DAO y DTO para gestionar de forma segura la persistencia de puntajes en una base de datos local. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-07** | El sistema debe mostrar un módulo de ranking histórico consultando la base de datos para listar las mejores puntuaciones de los jugadores. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |

## 2. Requerimientos No Funcionales (RNF)

| Nro | Descripción | Usuario Funcional | Email |
| :--- | :--- | :--- | :--- |
| **RNF-01** | La aplicación debe ser desarrollada íntegramente en el lenguaje de programación Java haciendo uso del entorno de desarrollo IntelliJ IDEA. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RNF-02** | Todos los paquetes, clases, métodos, atributos y variables del código fuente deben mantener una estricta nomenclatura en idioma español. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RNF-03** | El bucle principal del juego (Game Loop) debe estar optimizado para garantizar una ejecución fluida y constante a 60 FPS. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |