# Real-Time Messaging System

A full-stack messaging application originally developed as a collaborative Operating Systems course project in 2025. It explores network programming, asynchronous I/O, multithreading and database persistence through a React interface and a C++ WebSocket server.

## Features

- User registration and login
- Real-time messaging across seven chat rooms
- Persistent message history using SQLite
- Asynchronous WebSocket communication and queued writes
- Thread pool based on hardware concurrency
- Parameterized SQL queries and database retry logic
- Unit, functional, performance and stress test source code

## Technology stack

- Frontend: React, JavaScript, CSS, React Router
- Backend: C++, Boost.Asio, Boost.Beast, nlohmann/json
- Database: SQLite
- Password hashing: OpenSSL SHA-256 (original educational implementation)
- Build and testing: CMake, Google Test

## Project structure

- `message-app/` — React web application
- `server/src/` — WebSocket server and database management
- `server/test/` — automated test source files

## Local development

Install a C++17 compiler, CMake, Boost.System, SQLite3 development libraries, OpenSSL development libraries and nlohmann/json. Google Test is required only when building the tests. Install Node.js and npm for the frontend.

From the repository root, configure and build the backend:

```sh
cmake -S server -B server/build -DBUILD_TESTING=OFF
cmake --build server/build --config Release
```

Run the generated `messaging_server` executable from the `server` directory (typically `./build/messaging_server` on Linux/macOS or `build/Release/messaging_server.exe` for a multi-configuration Windows generator). The server listens on loopback port 9000 and creates `local.db` automatically.

In a separate terminal:

```sh
cd message-app
npm ci
npm start
```

Open http://localhost:3000 and register a synthetic test account. To build tests, configure with `-DBUILD_TESTING=ON`, build, then run `ctest --test-dir server/build -C Release --output-on-failure`.

The recovered snapshot and replacement CMake configuration have not been fully built or tested. Dependency versions and platform-specific build steps may need adjustment.

## Privacy and limitations

This is an archived academic prototype, intended only for local demonstrations using synthetic data. The original implementation uses unencrypted WebSockets and unsalted SHA-256 password hashing, does not enforce authenticated room membership or sender identity, and broadcasts messages to connected sessions. Shared-state synchronization also requires review. Do not expose this application to the internet or use real credentials or private conversations. Database files and raw credential/message logging are excluded from this cleaned snapshot.

Originally developed as a group project; this repository preserves the collaborative implementation rather than claiming sole authorship.
