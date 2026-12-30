# Bank System

An early academic C++ console project that simulates basic banking operations. Built to practice object-oriented programming, domain modeling and persistent application state, rather than to provide a production banking platform.

## Features

- Client and user management, login and permission checks.
- Deposits, withdrawals, transfers, transfer history and balance summaries.
- Currency management and exchange calculations.
- File-based storage and input validation.

## Architecture

```mermaid
flowchart TD
 A[Console menus and screens] --> B[Client, user and currency classes]
 A --> C[Input validation and utilities]
 B --> D[Text-file persistence]
```

`clsPerson` provides a shared base for `clsBankClient` and `clsUser`. Dedicated screen classes organize operations, while domain classes encapsulate account and user state and handle record serialization. This is an early OOP design, not a fully separated layered architecture.

## Running locally

Open `Bank System/Bank System.sln` in Visual Studio with the Desktop development with C++ workload. Build and run the console project with its academic data files available in the working directory. The project uses Microsoft-specific C++ extensions.

## Engineering lessons and limitations

The project illustrates inheritance, encapsulation, reusable validation, permission handling and persistence. Its flat-file storage, floating-point balances and reversible credential encoding are educational implementations, not suitable for real financial workloads. Transfers do not provide database-backed atomicity or concurrency guarantees. A production redesign would require fixed-precision money, secure password hashing, transactional persistence and comprehensive tests.

The original repository describes its sample records as dummy academic data. Do not use real customer information or credentials.
