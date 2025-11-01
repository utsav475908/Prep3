# User Directory App

A modern iOS application built with SOLID principles and MVVM architecture.

## Technologies Used

- **SwiftUI** - Declarative UI framework
- **Combine** - Reactive programming framework
- **async/await** - Modern concurrency
- **Swift Package Manager** - Dependency management and modularization
- **XCTest** - Unit testing framework

## Architecture

### SOLID Principles
- **S** - Single Responsibility: Each class has a single purpose
- **O** - Open/Closed: Open for extension, closed for modification
- **L** - Liskov Substitution: Protocols enable substitutability
- **I** - Interface Segregation: Focused protocols
- **D** - Dependency Inversion: Depend on abstractions, not concretions

### MVVM Pattern
- **Model** - Data structures and business logic
- **View** - SwiftUI views (declarative)
- **ViewModel** - Observable objects that prepare data for views

### Modularization
- **Networking** - Reusable network layer
- **UserFeature** - User-related functionality
- **Shared** - Common utilities (extensible)

## Features

- User list with pull-to-refresh
- User detail screen
- Error handling with fallback API
- Dependency injection for testability
- Unit tests for ViewModels and networking

## Assumptions & Improvements

### Assumptions
1. Primary API endpoint might fail, so implemented fallback, yet to implement should I be told.
2. Simple user model with basic information
3. Mock API returns array of users directly

### Potential Improvements
1. Add local caching (Core Data/UserDefaults)
2. Implement pagination for large datasets
3. Add image loading and caching
4. Implement proper error handling with retry mechanisms
5. Add UI snapshot testing
6. Implement coordinator pattern for navigation
7. Add dark mode support
8. Implement search and filtering
9. Add pull-to-refresh animations
10. Implement proper logging system

## Running the Project

1. Open Company.xcworkspace and wait for the framework to build.
2. Build and run the project
3. Unit tests can be run via Product → Test or Cmd+U on individual module.

## API Endpoints

- Primary: `https://fake-json-api.mock.beeceptor.com/users`
- Fallback: `https://jsonplaceholder.typicode.com/users`


# Architecture Diagram

## Modular iOS App Architecture (MVVM + SOLID)

This document illustrates the layered, modular architecture of the Modern iOS App.

## Layer Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        ModernIOSApp                              │
│                    (Application Entry)                           │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              AppContainer (DI)                             │  │
│  │  • URLSessionHTTPClient → HTTPClient                      │  │
│  │  • UsersService → UsersServiceProtocol                    │  │
│  │  • UsersRepository → UsersRepositoryProtocol              │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│                      UsersFeature                                │
│              (Presentation Layer - SwiftUI)                      │
│                                                                   │
│  ┌────────────────────┐      ┌────────────────────┐            │
│  │  UsersListView     │      │  UserDetailView    │            │
│  │  (SwiftUI)         │      │  (SwiftUI)         │            │
│  └────────┬───────────┘      └────────┬───────────┘            │
│           │                           │                         │
│  ┌────────▼───────────┐      ┌───────▼────────────┐           │
│  │UsersListViewModel  │      │UserDetailViewModel │           │
│  │• @Published state  │      │• @Published user   │           │
│  │• Uses Combine      │      │                    │           │
│  └────────┬───────────┘      └────────────────────┘           │
└───────────┼───────────────────────────────────────────────────┘
            │
            ↓ (observes)
┌─────────────────────────────────────────────────────────────────┐
│                      UsersAPI                                    │
│                   (Domain Layer)                                 │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              User (Model)                                  │  │
│  │  • id: Int                                                │  │
│  │  • name: String                                           │  │
│  │  • email, phone, website                                  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │         UsersRepository (Implementation)                   │  │
│  │  • Implements UsersRepositoryProtocol                     │  │
│  │  • Delegates to UsersService                              │  │
│  └───────────────────────┬───────────────────────────────────┘  │
│                          │                                      │
│  ┌───────────────────────▼───────────────────────────────────┐  │
│  │         UsersService (Implementation)                      │  │
│  │  • Implements UsersServiceProtocol                        │  │
│  │  • Uses HTTPClient for network calls                      │  │
│  │  • Constructs Endpoint                                    │  │
│  └───────────────────────┬───────────────────────────────────┘  │
└──────────────────────────┼──────────────────────────────────────┘
                           │
                           ↓ (uses)
┌─────────────────────────────────────────────────────────────────┐
│                    CoreNetworking                                │
│                (Infrastructure Layer)                            │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │          HTTPClient (Protocol)                             │  │
│  │  func fetch<T: Decodable>(_ endpoint: Endpoint) async throws -> T  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                           ↑                                      │
│                           │ implements                           │
│  ┌────────────────────────┴───────────────────────────────────┐  │
│  │       URLSessionHTTPClient (Concrete)                      │  │
│  │  • URLSession-based implementation                         │  │
│  │  • JSON decoding with snake_case support                   │  │
│  │  • Async/await                                             │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │            Endpoint (DTO)                                  │  │
│  │  • url, method, headers                                   │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│                        External API                              │
│          https://fake-json-api.mock.beeceptor.com/users          │
└─────────────────────────────────────────────────────────────────┘
```



## Dependency Flow

```
Flow of Dependencies (Top to Bottom):
─────────────────────────────────────────────────────────

ModernIOSApp
    ↓
UsersFeature (Presentation)
    ↓
UsersAPI (Domain/Business Logic)
    ↓
CoreNetworking (Infrastructure)
    ↓
External API

Test Targets mirror the same dependency structure.
```

## SOLID Principles Applied

### 1. **Single Responsibility Principle (SRP)**
- `URLSessionHTTPClient`: only handles network communication
- `UsersService`: only handles user data fetching logic
- `UsersRepository`: only handles data orchestration
- Each ViewModel: only manages state for its view
- Each View: only handles UI rendering

### 2. **Open/Closed Principle (OCP)**
- Protocols (`HTTPClient`, `UsersServiceProtocol`, `UsersRepositoryProtocol`) allow extension without modification
- Can add new implementations (e.g., `MockHTTPClient`) without changing existing code

### 3. **Liskov Substitution Principle (LSP)**
- Any implementation of `HTTPClient` can replace `URLSessionHTTPClient` without breaking functionality
- Protocol implementations are substitutable

### 4. **Interface Segregation Principle (ISP)**
- Protocols are small and focused
- `HTTPClient` has a single method
- Consumers only depend on what they need

### 5. **Dependency Inversion Principle (DIP)**
- High-level modules (ViewModels) depend on abstractions (protocols), not concrete implementations
- `AppContainer` wires concrete implementations to abstractions
- All dependencies point inward toward abstractions

## MVVM Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      VIEW (SwiftUI)                      │
│  • Declarative UI                                        │
│  • Stateless                                             │
│  • Responds to ViewModel state changes                  │
│  • UsersListView, UserDetailView                         │
└────────────────────────────┬────────────────────────────┘
                             │ observes via Combine
                             ↓
┌─────────────────────────────────────────────────────────┐
│                   VIEW MODEL                             │
│  • ObservableObject                                      │
│  • @Published properties                                 │
│  • Business logic and state management                  │
│  • UsersListViewModel, UserDetailViewModel              │
└────────────────────────────┬────────────────────────────┘
                             │ uses protocols
                             ↓
┌─────────────────────────────────────────────────────────┐
│                      MODEL                               │
│  • Domain models                                         │
│  • User                                                  │
│  • Business entities                                     │
└─────────────────────────────────────────────────────────┘
```

## Data Flow

```
User Action
    ↓
View (SwiftUI)
    ↓
ViewModel (ObservableObject)
    ↓
Repository (Protocol)
    ↓
Service (Protocol)
    ↓
HTTPClient (Protocol)
    ↓
URLSessionHTTPClient (Implementation)
    ↓
External API
    ↓
Response flows back up
    ↓
ViewModel updates @Published properties
    ↓
View automatically re-renders (Combine)
```

## Test Strategy

```
┌─────────────────────────────────────────────────────────┐
│              CoreNetworkingTests                         │
│  • Tests HTTPClient protocol                            │
│  • Tests Endpoint creation                              │
│  • Mock data for testing                                │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                UsersAPITests                             │
│  • Tests UsersService with mock HTTPClient              │
│  • Tests JSON parsing                                   │
│  • Tests error handling                                 │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│              UsersFeatureTests                           │
│  • Tests ViewModels with mock Repository                │
│  • Tests state transitions                              │
│  • Tests Combine publishers                             │
└─────────────────────────────────────────────────────────┘
```

## Module Dependencies

```
ModernIOSApp
    ├─ depends on: UsersFeature
    │   └─ depends on: UsersAPI
    │       └─ depends on: CoreNetworking
    │
    └─ includes: DI Container (AppContainer)

Test Targets mirror production module dependencies.
```

## Key Technologies

- **SwiftUI**: Declarative UI framework
- **Combine**: Reactive programming with `@Published` and `ObservableObject`
- **Async/Await**: Modern concurrency for network calls
- **Protocol-Oriented**: All dependencies use protocols
- **Modular Architecture**: Separate frameworks for each layer
- **Dependency Injection**: `AppContainer` manages dependencies
- **Unit Testing**: Each module has its own test target

## Benefits of This Architecture

1. **Testability**: Easy to mock dependencies at each layer
2. **Maintainability**: Clear separation of concerns
3. **Scalability**: Easy to add new features or modules
4. **Reusability**: CoreNetworking can be used across features
5. **Flexibility**: Can swap implementations without affecting consumers
6. **SOLID Compliance**: All five principles applied throughout



// Cursor helped me to achieve a lot but SPM thing, I have done.
// As a human , I have shared my work progression in folder SPM_ Adventures_Snapshot , I should have shared in small commits but due to time concern, a snapshot rather of building SPM (and resolving errors and dependencies) while progressing.
