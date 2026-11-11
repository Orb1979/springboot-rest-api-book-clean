This project is created in a spring Classical layered architecture:
```
# Runtime call flow and Dependency direction (compile time flow)
# (although the runtime flow will also go up again in some cases)

Presentation (controllers, DTOs)
    v
Service (business logic, workflows)
    v
Repository (Spring Data interface, extends JpaRepository)
    v
Database
```


I would like to transform it to a clean architecture:
```
## Runtime call flow   

BookController (web)
    v
BookService (application)  < ─── > runs domain behavior
    │  calls the port (interface declared in domain, implemented in infrastructure):
    v
BookRepositoryImpl (infrastructure)
    v
SpringDataBookRepository 
    v
Database
    

## Dependency direction

Presentation
    | controllers call *UseCase interfaces, import DTOs from Application
    v
Application
    | *UseCase interfaces
    | DTOs and exceptions live here
    |
    | uses
    v
Domain
    |
    entities (JPA-annotated) + *Repository port interfaces (plain Java)
    ^
    | implements
    |
Infrastructure
    |
    +--> BookRepositoryImpl (adapter)
            |
            | delegates to: `private final SpringDataBookRepository delegate`
            v
        SpringDataBookRepository (extends JpaRepository)
            |
            v
        Database
```

Choices:
- Domain purity: Pragmatic: JPA on domain models (Not using 'Pure Domain' option)
- Use case style: Interface per aggregate (Not using 'Interface per operation' option)
- Class layout: One service class per aggregate

What crosses the Application ↔ Presentation boundary? 
- DTOs cross the boundary  (Not Using Commands in, domain out)

Reason
- Both options keep the rule that matters most: domain entities never cross the boundary.
  Controllers don’t touch Book Entity, so you avoid lazy-loading surprises, accidental exposure of fields, 
  and web code calling domain behavior.
- weakness: returning the Book domain object (DTO) makes the controller depend on the domain’s getters, 
  so changing the domain can break the web layer. 

When to pick 'Using Commands in, domain out' instead: You’re going for pure Clean Architecture with the application 
layer fully framework-free.

---
Dependency rules that hold in the code:
- web -> application (use case interfaces and DTOs), never directly to domain or infrastructure
- application -> domain (entities and ports), never to infrastructure
- infrastructure -> domain (implements the ports), never to application or web

The current domain layer is what clean-architecture purists would call an anemic domain model: 
entities that are pure data bags (Lombok getters/setters + JPA annotations) with zero behavior.

Changed in this branch:
- business logic now in domain objects (only book had business logic)
- consolidated use case interfaces
- moved the DTO in their aggregate packages