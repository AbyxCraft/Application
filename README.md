# Application Task
# Introduction

We, the **Abycraft Server**, operate multiple Minecraft servers with different technical requirements and infrastructure components. To ensure long-term maintainability and scalability, we rely on **clean abstractions, modular architectures, and well-designed APIs**.

This application task is designed to evaluate your ability not only to write Minecraft plugins, but to **design robust, extensible software systems** suitable for production environments.

# Task Description

Develop a **modular multi-module project** that provides a **generic, configurable storage API for player data**. The storage backend must be switchable via configuration without requiring changes to dependent plugins.

The goal is to allow other plugins to access player data **without knowing which storage system is used internally**.

# Project Structure (Mandatory)

The project must consist of at least the following modules:

- **core-api**

    - Contains only interfaces, DTOs, and contracts

    - No Bukkit / Paper dependencies

- **core-implementation**

    - Contains the concrete implementations of the API

    - Handles storage selection and initialization

- **platform-paper**

    - Paper-specific implementation

    - Listeners, commands, lifecycle handling

# Storage System (Mandatory)

Implement a **pluggable storage system** that is fully controlled via `config.yml`.

**Required Backends**

- JSON or YAML (file-based storage)

- MySQL

**Requirements**

- Storage backend is selected exclusively via configuration

- Unified storage interface (e.g. `PlayerDataRepository`)

- Strict separation between API and implementation

- Asynchronous read/write operations

- No synchronous I/O on the main thread

- Proper error handling and reconnect logic for MySQL

# Player Data Model

For each player, the following data must be stored:

- UUID

- Last known username

- First join timestamp

- Last join timestamp

- Total playtime

- Join count

The data must:

- be loaded on player join

- be cached in memory

- be saved on player quit and plugin shutdown

# API Design (Mandatory)

The API must be designed so that **external plugins** can consume it safely and easily.

Example components (names can may vary):

- `PlayerDataService`

- `PlayerData`

- `StorageProvider`

Requirements:

- Clear and complete JavaDocs

- Null-safety (e.g. JetBrains annotations)

- No direct access to implementation classes

# Commands & Administration

Implement at least the following commands:

- `/playerdata <player>` – Displays all stored player data

- `/playerdata reload` – Reloads configuration files

Requirements:

- Proper permission checks

- Clean error handling

- No business logic inside command classes

# Configuration

**config.yml**

- Storage type (MYSQL / JSON)

- MySQL credentials

- Cache configuration

**messages.yml**

- All player-facing messages

- Placeholder support

# Technical Requirements

- **Java 21** or higher

- Paper (no pure Spigot implementations)

- Maven or Gradle

- Clean package and module structure

- No copy-paste code from existing plugins or anything else

# Expectations

- **Multi-module project structure**

- **Clean and meaningful Git commit history**

- Well-reasoned architectural decisions

- Readable, maintainable code

# Optional / Bonus

- Redis as an additional storage backend

- Publishing the API via a Maven repository

- GitHub Actions or similar CI pipeline

- LuckPerms integration

- Developer documentation for the API

- Unit tests for storage logic

# Submission

- Public GitHub repository

- Project must be buildable without manual steps

- A comprehensive `README.md` including:

    - Project overview

    - Architecture explanation

    - Module breakdown

    - Configuration examples

# Evaluation Criteria

- API and architecture design

- Separation of concerns

- Performance and thread safety

- Code quality and maintainability

- Git usage and documentation quality
