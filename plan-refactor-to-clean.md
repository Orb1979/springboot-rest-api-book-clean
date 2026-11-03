This project is created in a spring Classical layered architecture:
```
Presentation (controllers, DTOs)
    |
    v
Service (business logic, workflows)
    |
    v
Repository (Spring Data interface, extends JpaRepository)
    |
    v
Database
```


I would like to transform it to a clean architecture:
```
## Dependency direction

Presentation
    |
    | controllers call *UseCase interfaces, import DTOs from Application
    v
Application
    |
    | *UseCase interfaces (one per operation, implemented by *Service)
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
            v
        SpringDataBookRepository (extends JpaRepository)
            |
            v
        Database
        
        
## Runtime call flow   

    BookController (web)
        │
        ▼
    BookService (application)  < ─── > runs domain behavior
        │
        │  calls the port (interface declared in domain, implemented in infrastructure):
        │ 
        ▼
    BookRepositoryImpl (infrastructure)
        ▼
    SpringDataBookRepository → Database
 
```

Choices:
- Domain purity: Pragmatic: JPA on domain models (Not using 'Pure Domain' option)
- Use case style: Interface per aggregate (Not using 'Interface per operation' option)
- Class layout: One service class per aggregate

What crosses the Application ↔ Presentation boundary? 
- 1.Commands in, domain out 
- 2.DTOs cross the boundary 

Using option 2, because:
- Both options keep the rule that matters most: domain entities never cross the boundary.
  Controllers don’t touch Book, so you avoid lazy-loading surprises, accidental exposure of fields, 
  and web code calling domain behavior.
- Option 1’s extra ceremony (six command records and three mappers) mostly copies fields from one shape to another.
- Option 1 also has a quiet weakness: returning the Book domain object makes the controller depend on the 
  domain’s getters, so changing the domain can break the web layer. 

When to pick option 1 instead: You’re going for pure Clean Architecture with the application layer fully framework-free.

---
Dependency rules that hold in the code:
- web -> application (use case interfaces and DTOs), never directly to domain or infrastructure
- application -> domain (entities and ports), never to infrastructure
- infrastructure -> domain (implements the ports), never to application or web

**Important** \
the business logic did not move to the domain. \
The refactor changed the dependency structure (ports, adapters, use case interfaces), 
but the behavior stayed where it was, in the services. 

The current domain layer is what clean-architecture purists would call an anemic domain model: 
entities that are pure data bags (Lombok getters/setters + JPA annotations) with zero behavior.

Changed in this branch:
- business logic now in domain objects (only book had business logic)
- consolidated use case interfaces
- moved the DTO in their aggregate packages