#### EntityManager vs CRUDRepository vs JPARepository
* 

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