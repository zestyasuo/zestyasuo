# Software Engineering Portfolio

I build systems software in C and C++ and applications in Kotlin, TypeScript, and Python. These projects span algorithms, concurrency, networking, data pipelines, and multiplayer game development.

## Featured projects

- **[RTS Clicker](https://github.com/zestyasuo/rts-clicker-portfolio)** is a real-time strategy game for Android and web. Online matches, solo play, and tutorials share a Kotlin game engine. [Play in your browser](https://rtsclicker.lordjordon.ru/web/).
- **[BOTC Script Translator](https://github.com/zestyasuo/botc-script-translator)** is a tool for translating and formatting Blood on the Clocktower scripts for print and export. It pairs a Svelte interface with a Python API and CLI for compiling, validating, and indexing localized data. [Open the translator](https://botc.lordjordon.ru/).

## Selected School 21 projects

| Project | What I built | Local verification |
| --- | --- | --- |
| [push_swap](https://github.com/zestyasuo/push-swap-portfolio) | A C program that sorts integers using operations on two stacks. It combines rank compression, chunk-based sorting, and a separate instruction checker. | Built both tools. Checked 60 generated inputs against an independent simulator and the bundled checker. |
| [Philosophers](https://github.com/zestyasuo/philosophers-portfolio) | A Dining Philosophers simulation in C using POSIX threads, mutex-protected forks, and a monitor for starvation and meal counts. | Built and ran both the meal-quota and single-philosopher starvation scenarios. |
| [ft_containers](https://github.com/zestyasuo/ft-containers-portfolio) | C++98 implementations of vector, stack, and a binary-search-tree map, with custom iterators and allocator-backed vector storage. | Built and ran the included comparisons against the standard library. |

## School 21 project retrospectives

These entries describe work I did during the program. Some survive as partial snapshots, so the entries focus on the features I built and what I learned.

### minishell

I worked with a teammate on a Unix-style shell in C. It brought together an interactive prompt, command parsing, environment-variable expansion, and execution of built-ins and external programs. A later surviving snapshot includes pipelines, input and output redirection, and heredocs. The project taught me how a shell connects processes through file descriptors and how descriptor ownership affects when a pipeline finishes.

### minitalk

I wrote a C client and server that send text between Unix processes using `SIGUSR1` and `SIGUSR2`. The client encodes each byte as bits and waits for an acknowledgment before sending the next bit. The project taught me how to design a small message protocol and coordinate two processes with signals.

### ft_transcendence

I built the web platform for a Pong project end to end using Vue, NestJS, and PostgreSQL. My work covered signup and login, JWT sessions, TOTP two-factor authentication, user profiles, and friend requests. I also set up the frontend, API, and database in Docker Compose.

A highlight was **Sign in with 42**. I implemented the OAuth 2.0 flow from the Vue sign-in screen through the Passport callback in NestJS. The backend found or created the local account from the 42 identity and connected it to the app’s session and two-factor sign-in flow. The project taught me how to translate an external identity into an application account and manage what happens after the provider redirects back.

| Project | What I worked on and learned |
| --- | --- |
| **webserv** | Worked on a C++98 HTTP server with a `poll()` event loop, config-based routing, static files, and CGI. Learned how a server manages sockets, parses requests, and delegates requests to another process. |
| **so_long** | Built a tile-based C game with MiniLibX, map validation, movement, and collectibles. Learned how to turn a text format into game state and update it from keyboard events. |
| **cub3D** | Built a scene parser, map validation, and a 2D minimap for a graphics prototype. Learned how to represent occupied cells and player position from a scene file. |
| **Inception** | Set up Nginx, WordPress, and MariaDB with custom images and persistent volumes. Learned how containers communicate and how service data survives a restart. |
| **C++ modules 00–08** | Practiced object lifetime, operator overloading, inheritance, polymorphism, exceptions, casts, templates, and STL algorithms. |
| **NetPractice** | Practiced calculating IPv4 subnets and reasoning about which addresses and routes a host needs to reach another network. |
