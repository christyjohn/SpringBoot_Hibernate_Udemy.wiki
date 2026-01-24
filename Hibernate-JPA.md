### EntityManager

#### Entity Class
* Must be annotated with `@Entity`
* Must have a public or protected no-args constructor
* Classes must be annotated with `@Table(name="<table_name?")
* Fields must be annotated with `@Column(name='<column_name>'), fields of primary fields should be annotated by `@id`