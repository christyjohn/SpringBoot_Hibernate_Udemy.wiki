#### Read [Spring Data JPA Documentation](https://docs.spring.io/spring-data/jpa/reference/jpa.html[text](url)) for more.

#### EntityManager vs CRUDRepository vs JPARepository
* EntityManager - Low-level (core JPA), manually injected using `@PersistenceContext` and used directly in code, maximum flexibility. Can use native SQL or complex JPQL
* CRUDRepository - High-level (Spring Data), basic CRUD operations; Spring Data automatically generates the implementation at runtime based on the interface and method names; limited to method name-derived queries or simple @Query annotations
* JPARepository - High-level (Spring Data), CRUD, plus sorting, pagination, and batch operations;  Spring Data automatically generates the implementation at runtime; More flexible than CrudRepository, supports JPA-specific features, and Query by Example.

#### Entity Class
* Must be annotated with `@Entity`.
* Must have a public or protected no-args constructor.
* Classes must be annotated with `@Table(name="<table_name?").
* Fields must be annotated with `@Column(name='<column_name>'), fields for primary fields should be annotated with `@id`.
* Primary keys should be annotated with the strategy for creating the id. `@GeneratedValue(stratgy=GenerationType.IDENTITY)`. 
* Prominent strategies are 
    * GenerationType.IDENTITY (This offloads the id creation strategy to the underlying DB engine)
    * GenerationType.AUTO (either identity column, sequence, or table, depending on the underlying DB)
    * GenerationType.SEQUENCE (using database sequence)
    * GenerationType.TABLE (use an underlying table to ensure uniqueness)
    * GenerationType.UUID(use a globally unique identifier (UUID) to ensure uniqueness)
    * You may create a custom strategy by creating an implementation of `org.hibernate.id.IdentifierGenerator` and overriding the `public Serializable generate(...)` method.
* If column name and field name are the same, it is optional to use `@Column`. (Not Recommended: Refactoring may create inconsistencies. The same is with table names.)
* Fields in Beans like firstName should correspond to the column name of first_name in the table.

#### @Transactional
The `@Transactional` annotation in Spring Boot is a powerful tool for declarative transaction management, ensuring that a series of database operations are treated as a single, atomic unit of work. 

* **Key Concepts**
    **ACID Properties**: It ensures data integrity by adhering to the ACID (Atomicity, Consistency, Isolation, Durability) principles.
    **Automatic Rollback**: By default, the transaction automatically rolls back if an unchecked exception (like RuntimeException or Error) is thrown during the method execution. If the method completes successfully, the transaction is committed.
    **AOP Implementation**: Spring uses Aspect-Oriented Programming (AOP) with proxies to implement this. When a method is called on an annotated bean from another bean, the proxy intercepts the call, starts a transaction, invokes the method, and then commits or rolls it back.

* **Configuration Attributes**
    The `@Transactional` annotation includes attributes to customize transaction behavior. 
    * Key attributes include: 
        * **propagation**: Controls how transaction boundaries interact, with common options like REQUIRED (join or create a transaction) and REQUIRES_NEW (start a new transaction).
        * **isolation**: Sets the database isolation level to manage concurrent access.
        * **readOnly**: Indicates read-only operations for potential performance optimizations.
        * **rollbackFor / noRollbackFor**: Explicitly defines which exceptions trigger or prevent a transaction rollback.
        * **timeout**: Specifies the maximum duration for a transaction. 

* **Important Pitfalls**
Be aware of potential issues when using `@Transactional`: 
    * **Self-Invocation**: Calling a transactional method from within the same class will not engage transaction management due to the bypassed AOP proxy.
    * **Method Visibility**: The annotation is typically effective only on public methods with Spring's default proxying.
    * **Checked Exceptions**: By default, checked exceptions do not cause a rollback; this must be configured using rollbackFor
#### Automatically create DB schema through code
* application.properties - spring.jpa.hibernate.ddl-auto=PROPERTY-VALUE
    * PROPERTY-VALUE
        * none         - No action will be performed.
        * create       - Database tables are dropped, followed by the creation of database tables.
        * create-drop  - Database tables are dropped, followed by the creation of database tables. On application shutdown, drop the database tables. Useful for unit testing.
        * validate     - Validate the database tables' schema.    
        * update       - Update the database tables' schema. If you want to create tables once and keep the data. Be careful... only use for basic projects, as this will ALTER the schema on the latest code updates.
#### Annotations for DAO
* `@Repository` - sub annotation of `@Component` - Automatically registers the DAO implementation and provides translationof any JDBC-related exceptions (Checked JDBC exceptions will be converted to unchecked exceptions)


