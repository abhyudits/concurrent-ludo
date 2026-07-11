# Multithreaded Ludo Simulator

A concurrent Ludo game built in C++17 using Raylib, demonstrating thread-safe UI rendering and game state management.

## Features

* **Concurrency Engine:** Utilizes POSIX threads (`pthreads`) to handle simultaneous game logic and player states.
* **Strict Synchronization:** Employs mutexes (`pthread_mutex_t`) and binary semaphores (`sem_t`) to prevent race conditions during parallel dice rolls and turn transitions.
* **Interactive UI:** Real-time 2D rendering of the game board, tokens, and scores using the Raylib graphics library.
