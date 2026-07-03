# Spring Exception Handling Flow

```
Request → Controller → Service
                     ↓
              Exception thrown
                     ↓
          DispatcherServlet catches it
                     ↓
     @RestControllerAdvice handler runs
                     ↓
           HTTP Response sent back
```
