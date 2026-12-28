# Bulls and Cows game 

![gif](https://github.com/kochkozharov/bulls-and-cows/blob/master/images/Peek%202024-08-16%2022-58.gif)

Multiplayer [game](https://en.wikipedia.org/wiki/Bulls_and_cows) using IPC provided by shared memory objects and `mmap` syscall.

## Build and play on Linux

You need CMake 3.20 or newer and a C++20 compiler with `<format>` support. Tested with GCC 14 on Linux. The server uses `/proc` to communicate with clients.

From the project root, run

```bash
cmake -S . -B build
cmake --build build -j 2
```

Open three terminals in the project directory on the same machine.

1. Start the server with `./build/game_server`.
2. Run `./build/game_client` in the second terminal and enter `create 2` to start a two-player game.
3. Run `./build/game_client` in the third terminal and enter `connect` to join.

Enter a four-digit guess in each client, for example `1234` and `2345`. Both players will see the guesses and the number of bulls and cows for each guess.
