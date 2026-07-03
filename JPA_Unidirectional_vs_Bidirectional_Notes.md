# JPA Relationships: Unidirectional vs Bidirectional (Complete Notes)

## 1. The Biggest Misunderstanding

During this discussion, the main thing that caused confusion was:

> "Does unidirectional/bidirectional determine the type of relationship or the number of tables?"

### Answer

**No.**

There are actually **two separate concepts**:

1. **Relationship Type**
   - One-to-One
   - One-to-Many
   - Many-to-One
   - Many-to-Many

2. **Relationship Direction**
   - Unidirectional
   - Bidirectional

These are independent concepts.

---

## 2. Relationship Type vs Direction

### Relationship Type

Answers:

> How many records can be associated?

Example:

```text
One Rider -> Many Vehicles
```

This is:

```text
One-to-Many
```

and from the other side:

```text
Many-to-One
```

### Relationship Direction

Answers:

> From which side can I navigate?

Example:

```text
Rider ------> Vehicle
```

Can do:

```java
rider.getVehicles();
```

Cannot do:

```java
vehicle.getRider();
```

This is **Unidirectional**.

Example:

```text
Rider <------> Vehicle
```

Can do:

```java
rider.getVehicles();
vehicle.getRider();
```

This is **Bidirectional**.

---

## 3. What You Misunderstood

You initially thought:

```text
Student -> Book

Student side = Many-to-One
Book side = Many-to-One

Therefore Many-to-Many = Many-to-One + Many-to-One
```

This is incorrect.

### Correct Understanding

Suppose:

```text
Student S1 has B1, B2
Student S2 has B2, B3
```

From Student side:

```text
One Student -> Many Books
```

From Book side:

```text
One Book -> Many Students
```

Combining both sides:

```text
Many Students <-> Many Books
```

Therefore:

```text
Many-to-Many
```

---

## 4. Rider and Vehicle Example

Assume:

```text
One Rider owns many Vehicles
One Vehicle belongs to one Rider
```

### Rider Perspective

```text
One Rider -> Many Vehicles
```

```java
@OneToMany
List<Vehicle> vehicles;
```

### Vehicle Perspective

```text
Many Vehicles -> One Rider
```

```java
@ManyToOne
Rider rider;
```

---

## 5. Unidirectional Relationship

Only one side knows the other side.

```java
@Entity
class Vehicle {

    @ManyToOne
    @JoinColumn(name = "rider_id")
    private Rider rider;
}

@Entity
class Rider {
}
```

Navigation:

```java
vehicle.getRider(); // works
```

But:

```java
rider.getVehicles(); // not possible
```

Visual:

```text
Vehicle -----> Rider
```

### When to Use

Use unidirectional when you only need access in one direction.

Example:

```text
RefreshToken -> User
```

Need:

```java
token.getUser();
```

But never:

```java
user.getTokens();
```

---

## 6. Bidirectional Relationship

Both entities know about each other.

```java
@Entity
class Rider {

    @OneToMany(mappedBy = "rider")
    private List<Vehicle> vehicles;
}

@Entity
class Vehicle {

    @ManyToOne
    @JoinColumn(name = "rider_id")
    private Rider rider;
}
```

Navigation:

```java
rider.getVehicles();
vehicle.getRider();
```

Visual:

```text
Rider <------> Vehicle
```

### When to Use

Use bidirectional when you need navigation from both sides.

---

## 7. Does Direction Affect Table Count?

**No.**

Direction only affects Java navigation.

### Unidirectional Example

```java
class Vehicle {
    @ManyToOne
    Rider rider;
}
```

Tables:

```text
Rider
Vehicle
```

Total: **2 tables**

### Bidirectional Example

```java
class Rider {
    @OneToMany(mappedBy = "rider")
    List<Vehicle> vehicles;
}

class Vehicle {
    @ManyToOne
    Rider rider;
}
```

Tables:

```text
Rider
Vehicle
```

Total: **2 tables**

---

## 8. What Actually Affects Number of Tables?

Not direction.

Instead:

```text
Relationship Mapping Strategy
```

determines table count.

### Foreign Key Strategy

```java
@ManyToOne
@JoinColumn(name = "rider_id")
private Rider rider;
```

Database:

```text
Vehicle
---------
id
rider_id
```

Tables:

```text
Rider
Vehicle
```

Total: **2 tables**

### Join Table Strategy

```java
@OneToMany
private List<Vehicle> vehicles;
```

Hibernate often creates:

```text
Rider
Vehicle
Rider_Vehicle
```

Total: **3 tables**

---

## 9. Why `mappedBy` Is Important

```java
@OneToMany(mappedBy = "rider")
List<Vehicle> vehicles;
```

`mappedBy = "rider"` means:

```text
The Vehicle entity owns the relationship.
```

Specifically:

```java
@ManyToOne
@JoinColumn(name = "rider_id")
private Rider rider;
```

owns it.

Therefore Hibernate does **not** create a join table.

---

## 10. Owning Side vs Inverse Side

### Owning Side

Contains:

```java
@JoinColumn
```

Example:

```java
@ManyToOne
@JoinColumn(name = "rider_id")
private Rider rider;
```

This side controls the foreign key.

### Inverse Side

Contains:

```java
mappedBy
```

Example:

```java
@OneToMany(mappedBy = "rider")
private List<Vehicle> vehicles;
```

This side mirrors the relationship.

---

## 11. Real Car Pooling Design

```java
@Entity
class Rider {

    @OneToMany(mappedBy = "rider")
    private List<Vehicle> vehicles;
}

@Entity
class Vehicle {

    @ManyToOne
    @JoinColumn(name = "rider_id")
    private Rider rider;
}
```

Database:

```text
RIDER
------
id
name

VEHICLE
--------
id
model
rider_id
```

Tables: **2**

Navigation:

```java
rider.getVehicles();
vehicle.getRider();
```

---

# Interview Summary

## Relationship Type

Determines:

```text
One-to-One
One-to-Many
Many-to-One
Many-to-Many
```

## Direction

Determines:

```text
Who can navigate to whom
```

```text
A -> B  = Unidirectional
A <-> B = Bidirectional
```

## Table Count

Determined by:

```text
Foreign Key
Join Table
Ownership
Mapping Strategy
```

Not by:

```text
Unidirectional
Bidirectional
```

---

# Golden Rule

### Question 1

How many objects are related?

Determines:

```text
One-to-One
One-to-Many
Many-to-One
Many-to-Many
```

### Question 2

From which side do I need navigation?

Determines:

```text
Unidirectional
Bidirectional
```

### Question 3

Where should the foreign key live?

Determines:

```text
@JoinColumn
mappedBy
Join Table
```
