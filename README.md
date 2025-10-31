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

// Cursor helped me to achieve a lot but SPM thing, I have done.
// As a human , I have shared my work progression in folder SPM_ Adventures_Snapshot , I should have shared in small commits but due to time concern, a snapshot rather of building SPM (and resolving errors and dependencies) while progressing.
