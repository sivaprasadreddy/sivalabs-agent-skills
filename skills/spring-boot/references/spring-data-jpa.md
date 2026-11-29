# Spring Data JPA

## Key principles

Follow these principles when using Spring Data JPA:

- Create `BaseEntity` for audit fields(`createdAt`, `updatedAt`) and extend all entities from it
- Create a Value Object to represent the primary key and use `@EmbeddedId` annotation
- Explicitly define **table names** for all entities
- Explicitly define **column names** for all fields
- For logically related fields, create a Value Object to represent them
- Use **optimistic locking** with `@Version` (declared in `BaseEntity`)
- Create repositories **only for aggregate roots**
- Prefer **meaningful method names** over long Spring Data JPA finder methods
- Use **constructor expressions** or **Projections** for read operations
- Use **default methods** for convenience operations

## Configure Spring Data JPA properties

```properties
spring.datasource.hikari.auto-commit=false
spring.jpa.show-sql=false
spring.jpa.open-in-view=false
spring.jpa.properties.hibernate.jdbc.batch_size=15
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
spring.jpa.properties.hibernate.connection.provider_disables_autocommit=true
spring.jpa.properties.hibernate.query.fail_on_pagination_over_collection_fetch=true
```

## IdentityGenerator

To use TSID, add the following dependency:

```xml
<dependency>
    <groupId>io.hypersistence</groupId>
    <artifactId>hypersistence-utils-hibernate-73</artifactId>
    <version>3.15.2</version>
</dependency>
```

Generate IDs in an `IdGenerator` utility using `TSID.Factory.getTsid().toString()`.

## Value Object for Primary Key

```java
public record UserId(String id) {
    public UserId {
        if (id == null || id.trim().isBlank()) {
            throw new IllegalArgumentException("User id cannot be null or empty");
        }
    }

    public static UserId of(String id) {
        return new UserId(id);
    }

    public static UserId generate() {
        return new UserId(IdGenerator.generateString());
    }
}
```

## Use JPA Auditing Support

**File:** `BaseEntity.java`

```java
import jakarta.persistence.Column;
import jakarta.persistence.EntityListeners;
import jakarta.persistence.MappedSuperclass;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;
import java.time.Instant;

@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

    @Column(name = "created_at", nullable = false, updatable = false)
    @CreatedDate
    protected Instant createdAt;

    @Column(name = "updated_at", nullable = false)
    @LastModifiedDate
    protected Instant updatedAt;
    
    @Version
    private int version;
    
    public Instant getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(Instant createdAt) {
        this.createdAt = createdAt;
    }

    public Instant getUpdatedAt() {
        return updatedAt;
    }

    public void setUpdatedAt(Instant updatedAt) {
        this.updatedAt = updatedAt;
    }
}
```

**Enable JPA Auditing** in your application configuration:

```java
@Configuration
@EnableJpaAuditing
public class JpaConfig {
}
```

### Example JPA Entity Class
While Creating a new JPA entity class, extend it from `BaseEntity`:

```java
import jakarta.persistence.*;

import java.util.Objects;

@Entity
@Table(name = "users")
class UserEntity extends BaseEntity {

    @EmbeddedId
    @AttributeOverride(name = "id", column = @Column(name = "id", nullable = false))
    private UserId id;

    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "addrLine1", column = @Column(name = "addr_line1", nullable = false)),
        @AttributeOverride(name = "addrLine2", column = @Column(name = "addr_line2")),
        @AttributeOverride(name = "city", column = @Column(name = "city"))
    })
    private Address address;

    @Enumerated(EnumType.STRING)
    @Column(name = "role", nullable = false)
    private Role role;

    //.. other fields


    // Protected constructor for JPA
    protected UserEntity() {}

    // Constructor with all required fields
    public UserEntity(UserId id,
                       Address address,
                       //...
                       Role role
                       ) {
        this.id = Objects.requireNonNull(id, "User id cannot be null");
        this.address = Objects.requireNonNull(address, "Address cannot be null");
        this.role = Objects.requireNonNull(role, "Role cannot be null");
        //...
    }

    // Factory method for creating new entities
    public static UserEntity create(Address address, Role role) {
        return new UserEntity(
                UserId.generate(),
                address,
                role);
    }

    public boolean isAdmin() {
        return role == Role.ROLE_ADMIN;
    }

    // Getters
}
```

### Example: UserRepository

**File:** `users/domain/UserRepository.java`

```java
interface UserRepository extends JpaRepository<UserEntity, UserId> {

    Optional<UserEntity> findByEmail(@Param("email") String email);

    // Convenience methods using default interface methods
    default UserEntity getByEmail(String email) {
        return this.findByEmail(email)
                .orElseThrow(() -> new ResourceNotFoundException("User not found with email: " + email));
    }
}
```
