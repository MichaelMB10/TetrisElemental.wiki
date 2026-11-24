# Requerimientos del Sistema - Tetris Elemental

## 1. Requerimientos Funcionales (RF)

| Nro | Descripción | Usuario Funcional | Email |
| :--- | :--- | :--- | :--- |
| **RF-01** | El sistema debe permitir iniciar partidas en modo Solitario o Multijugador Local 1v1 en simultáneo, además de navegar hacia el ranking histórico y salir de manera controlada desde el menú principal. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-02** | El sistema debe gestionar el control por teclado independiente para ambos jugadores (Teclas de flecha para P1 y WASD para P2) para rotar, mover izquierda/derecha y acelerar la caída. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-03** | El sistema debe generar aleatoriamente piezas con identidad visual elemental (Fuego e Hielo) manteniendo una caída estable y predecible, sin borrar bloques aleatorios ni alterar abruptamente la jugabilidad. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-04** | El sistema debe aplicar gravedad en cascada: al completar líneas, los bloques superiores descienden automáticamente rellenando los huecos vacíos y sumando puntaje. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-05** | El sistema debe permitir el enfrentamiento local 1v1 simultáneo con detección de colisiones independiente, acumulación de bloques y determinación de resultado al finalizar ambos tableros. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-06** | El sistema debe implementar el patrón de diseño DAO y DTO sobre JDBC para gestionar de forma segura el registro de jugadores y la persistencia de puntajes en PostgreSQL. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RF-07** | El sistema debe mostrar un módulo de ranking histórico consultando la base de datos para listar las puntuaciones registradas de los jugadores. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |

## 2. Requerimientos No Funcionales (RNF)

| Nro | Descripción | Usuario Funcional | Email |
| :--- | :--- | :--- | :--- |
| **RNF-01** | La aplicación debe ser desarrollada íntegramente en el lenguaje de programación Java con Swing y JDBC dentro del entorno de desarrollo IntelliJ IDEA. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RNF-02** | Los paquetes, clases, métodos, atributos y variables del código fuente deben mantener nomenclatura clara y coherente en idioma español. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |
| **RNF-03** | El bucle principal de renderizado y actualización del juego debe mantenerse fluido y estable durante las partidas en modo Solitario y 1v1. | @MichaelMB10 | michaele-bolanosc@unilibre.edu.co |