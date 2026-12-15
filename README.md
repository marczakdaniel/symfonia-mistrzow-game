# Symfonia Mistrzów — Symphony of Masters

![Unity](https://img.shields.io/badge/Unity-6-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-WebGL-blue)
![AI](https://img.shields.io/badge/Development-AI--Assisted-purple)

A Unity-based turn-based strategy game inspired by the board game 
**Splendor**, set in the world of classical music.

Developed as an engineering thesis project in Computer Science at 
the **University of Wrocław (2025)**, with a particular focus on 
exploring the potential of artificial intelligence in software 
engineering and game development.

## Live Demo

[![Play on itch.io](https://img.shields.io/badge/PLAY_ON-ITCH.IO-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://daniel4275.itch.io/symfonia-mistrzow-game)

The game is available as a WebGL build and can be played directly 
in a web browser without installation.

## Project Objectives

The primary objective of this project was to explore how artificial 
intelligence can support the software development lifecycle, from 
initial concept and architectural design to implementation and 
digital asset creation.

The project focused on:

- Exploring AI-assisted software development workflows.
- Investigating the potential of AI to accelerate development.
- Evaluating AI as a tool for architectural and technical discussions.
- Designing a modular, maintainable and extensible software architecture.
- Exploring generative AI for visual and audio asset creation.
- Identifying opportunities and limitations of AI-assisted development.

## Gameplay

Symphony of Masters is a turn-based strategy game that combines 
resource management, strategic planning and elements of classical 
music education.

### Key Features

- Local multiplayer for 2–4 players (hot-seat).
- Turn-based competitive gameplay.
- Resource collection and management.
- Card purchasing and reservation.
- Music-themed cards and concert halls.
- Animated user interface and transitions.
- Classical music educational elements.

## Screenshots

<img width="1183" height="664" alt="boardWindow" src="https://github.com/user-attachments/assets/d5492fda-f7ec-4814-b59e-0462a5ee08ca" />

<img width="1185" height="662" alt="concertWindow" src="https://github.com/user-attachments/assets/6fefcc4b-120f-436c-88b8-61a4f9b0646f" />

<img width="1181" height="664" alt="cardPurchaseWindow" src="https://github.com/user-attachments/assets/59c52e22-7a0a-4ea0-ac22-bd4089577fce" />


## Software Architecture

The project follows a **layered, event-driven architecture** with 
an MVP-inspired presentation layer extended by ViewModels.

The architecture was designed to separate presentation concerns 
from business logic, reduce coupling between application components 
and support future extensibility.

### Architecture Diagram

<img width="1300" height="922" alt="ViewModel" src="https://github.com/user-attachments/assets/dd162d8d-8a5c-4eb3-adb9-59f66e02a2d5" />


### Presentation Layer

The presentation layer is responsible for user interactions, 
visual representation and presentation-specific state management.

| Component | Responsibility |
|---|---|
| View | Renders the user interface and captures user interactions. |
| Presenter | Coordinates communication between the View, ViewModel and application logic. |
| ViewModel | Holds presentation-specific state and supports reactive UI updates. |

### Business Logic Layer

The business logic layer encapsulates game rules, application 
operations and domain state.

| Component | Responsibility |
|---|---|
| Command | Encapsulates individual application and gameplay operations. |
| Service | Implements game rules and domain-specific operations. |
| Model | Represents domain entities and the current game state. |

### Command System

The project implements a centralized asynchronous command execution 
system based on the Command design pattern.

Its main components include:

- **Command Factory** — centralizes command creation.
- **Command Service** — provides a unified interface for command execution.
- **Command Executor** — coordinates command execution.
- **Command Queue** — supports sequential processing of commands.

The command system separates user interactions from the underlying 
business logic and provides a controlled execution flow for 
asynchronous operations.

Source code: [Command System](Assets/Scripts/Commands)

### Asynchronous Event Bus

The project implements a custom asynchronous Event Bus to enable 
loosely coupled communication between application components.

Key features include:

- Strongly typed events.
- Asynchronous event publishing and handling.
- Priority-based event processing.
- Event subscription and unsubscription.
- Execution of handlers within the same priority group.
- Waiting for event processing to complete.

This approach allows application components to communicate through 
events without requiring direct references to one another.

Source code: [Async Event Bus](Assets/Scripts/Events/AsyncEventBus.cs)

### Reactive and Asynchronous Programming

The project uses **R3** for reactive programming and **UniTask** 
for asynchronous operations.

These libraries support:

- Reactive UI state synchronization.
- Observable-based user interactions.
- Asynchronous command execution.
- Event-driven communication.
- Coordination of animations and UI transitions.

### Design Patterns

The architecture incorporates several software design patterns:

| Pattern | Application |
|---|---|
| Model–View–Presenter | Separation of presentation logic and UI. |
| Command | Encapsulation of application operations. |
| Factory | Centralized command creation. |
| Observer | Reactive state and event observation. |
| Publish–Subscribe | Communication through the Event Bus. |
| Singleton | Centralized access to selected application services. |

## AI-Assisted Development

Artificial intelligence was explored as a development tool rather 
than as an in-game mechanic.

The project investigates how AI can complement traditional software 
engineering practices throughout different stages of development, 
while maintaining developer control over architectural decisions 
and implementation quality.

### Areas of AI Application

- **Software Architecture** — exploring architectural approaches, 
  discussing design patterns and evaluating technical alternatives.

- **Software Development** — supporting implementation, 
  refactoring, debugging and technical problem-solving.

- **Game Design** — exploring concepts, mechanics and thematic 
  consistency.

- **Visual Asset Generation** — creating illustrations and 
  graphical assets aligned with the game's artistic direction.

- **Audio Generation** — generating music for the game.

### AI Tools

| Tool | Application |
|---|---|
| Cursor | AI-assisted programming and codebase analysis. |
| ChatGPT | Architectural discussions and technical problem-solving. |
| Midjourney | Visual asset and illustration generation. |
| Suno | Music generation. |

## Technology Stack

### Core Technologies

| Technology | Purpose |
|---|---|
| Unity 6 | Game engine. |
| C# | Application and gameplay programming. |
| Universal Render Pipeline (URP) | Rendering. |
| WebGL | Browser-based deployment. |

### Libraries and Frameworks

| Library | Purpose |
|---|---|
| R3 | Reactive programming. |
| UniTask | Asynchronous programming. |
| DOTween | Animations and UI transitions. |
| Animation Sequencer | Animation sequencing. |
| TextMesh Pro | UI text rendering. |
| UIEffect | User interface visual effects. |

### Development and Design Tools

| Tool | Purpose |
|---|---|
| Cursor | AI-assisted development environment. |
| Figma | User interface design. |
| Canva | Visual design and asset preparation. |
| Git | Version control. |
| Fork | Git client. |

## Project Structure

The main application code is located in `Assets/Scripts/`.

```text
Assets/Scripts/
├── AnimationSequencer/
├── Commands/
├── Data/
├── Documentation/
├── Events/
├── Managers/
├── Models/
├── ReactiveObject/
├── Services/
└── UI/
```

| Directory | Responsibility |
|---|---|
| Commands | Command creation, execution and scheduling. |
| Data | Game data and configuration. |
| Events | Asynchronous event infrastructure. |
| Managers | Application coordination. |
| Models | Domain entities and game state. |
| ReactiveObject | Reactive state utilities. |
| Services | Game rules and business logic. |
| UI | Views, Presenters and ViewModels. |
| AnimationSequencer | Custom animation components. |

## Getting Started

### Requirements

- Unity Hub
- Unity Editor 6000.0.44f1
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/marczakdaniel/symfonia-mistrzow-game.git
```

1. Open Unity Hub.
2. Add the cloned project.
3. Open it using Unity Editor 6000.0.44f1.
4. Allow Unity to resolve project dependencies.
5. Open the game scene and enter Play Mode.

## Academic Context

This project was developed as an engineering thesis at the 
Institute of Computer Science, University of Wrocław.

**Original thesis title:**

> Implementacja gry mobilnej bazującej na mechanice gry Splendor 
> przy wykorzystaniu silnika Unity z użyciem narzędzi AI.

**Year:** 2025

## Author

**Daniel Marczak**

[GitHub](https://github.com/marczakdaniel)
