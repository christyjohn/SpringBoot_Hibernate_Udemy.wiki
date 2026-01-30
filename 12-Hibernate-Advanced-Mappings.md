### Entity LifeCycle
| **Operations**| **Description**|
|:--- | :--- |
| **Detach** | If entity is detached, it is not associated with a Hibernate session |
| **Merge** | If instance is detached from sesson, then merge will reattach to the session |
| **Persist** | Transitions new instances to managed state. Next flush/ commit will save in db |
| **Remove** | Transitions managed entity to be removed. Next flush / commit will delete from db |
| **Refresh** | Reload / synch object with data from db. Prevents stale data |

![Entity Lifecycle diagra](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2Al0GHWgJgIUvqgNAb87xlnQ.png)

1️⃣ **Transient State**
`Pure Java object – Hibernate doesn’t know it exists`
```
User user = new User();   // Transient
user.setName("Christy");
```
**Characteristics**
* Not associated with any Hibernate Session
* No database row
* No persistence tracking
* Garbage-collectable

2️⃣ **Persistent State**
`Managed by Hibernate inside Persistence Context`
```
session.save(user);   // or persist(user)
```
**Characteristics**
* Associated with a `Session`
* Hibernate tracks changes **(dirty checking)**
* Has a database identity (primary key)
* Automatically synchronized with DB at:
    * `flush()`
    * transaction commit
```
user.setName("John");  // Auto-detected, no explicit update()
```

3️⃣ **Detached State**
`Was persistent, but session is gone`
```
session.close();
// OR
session.evict(user);
```
**Characteristics**
* Has DB identity
* NOT tracked by Hibernate
* Changes are NOT auto-saved
* Common in:
    * Web apps
    * Microservices
    * DTO mapping
```
user.setName("Updated"); // Hibernate won't know
```
4️⃣ **Removed State**
`Scheduled for deletion`
```
session.remove(user); // or delete(user)
```
**Characteristics**
* Entity marked for deletion
* Actual DELETE happens on flush / commit
* Still managed until transaction ends

#### Lifecycle Transitions (Cheat Sheet) ####
| Action | From → To |
| :--- | ---: |
| new Entity() | — → Transient |
| save() / persist() | Transient → Persistent |
| close() / evict() | Persistent → Detached |
| merge() | Detached → Persistent |
| remove() | Persistent → Removed |
| commit() | Removed → Gone |

#### Visual Flow ####
```
        new
        ↓
   TRANSIENT
        |
   persist/save
        ↓
   PERSISTENT  ←── merge ── DETACHED
        |
      remove
        ↓
    REMOVED
        |
     commit
        ↓
     DELETED
```

### **Mappings**

**Cascade Types**
| **Cascade Type** | **Description** |
| :--- | :--- |
| **PERSIST** | If entry is persisted / saved, related entity will also be persisted |
| **REMOVE** | If entity is removed / deleted, related entity will also be removed |
| **REFRESH** | If entity is refreshed, related entity will also be refreshed |
| **DETACH** | If entity is detached (not associated with session), then related entity will also be detached | 
| **MERGE** | If entity is merged, then related entity will also be merged |
| **ALL** | All of the above cascade cases |

### @JoinColumn — _**Who owns the relationship?**_
`@JoinColumn is placed on the entity that contains the foreign key column`
**Rule of thumb**
`The table with the FK = the owning side`

### mappedBy — _**Who does NOT own the relationship?**_
`mappedBy` tells Hibernate:
`“The foreign key is managed on the other side.”`
**Key idea**
* mappedBy never creates a column
* It points to the field name on the owning entity

1️⃣ **One-to-One - Unidirectional** 

<img width="202" height="378" alt="One-to-One_Uni" src="https://github.com/user-attachments/assets/6f2280f7-4452-495c-8f81-6b8e264fcc38" />

- **Instructor** owns the relationship
- **InstructorDetail** is the inverse side

* **JoinColumn and mappedBy** 

```
@Entity
@Table(name = "instructor")
public class Instructor {
    ...
    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "instructor_detail_id")
    private InstructorDetail instructorDetail;
}
```

```
public class InstructorDetail {
   ...
   @OneToOne(mappedBy="instructorDetail", cascade = CascadeType.ALL)
    private Instructor instructor;
}
```

### Implementation ###
* **Entities**
```
@Entity
@Table(name="instructor_detail")
public class InstructorDetail {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name="id")
    private int id;

    @Column(name="youtube_channel")
    private String youtubeChannel;

    ...
}
```
```
@Entity
@Table(name="instructor")
public class Instructor {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name="id")
    private int id;

    @Column(name="first_name")
    private String firstName;

    ... 
	
    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "instructor_detail_id")
    private InstructorDetail instructorDetail;
}
```
* **DAO**
```
public interface AppDAO {
    void save(Instructor instructor);
}
```
```
@Repository
public class AppDAOImpl implements AppDAO {

    private EntityManager entityManager;

    @Autowired
    public AppDAOImpl(EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    @Override
    @Transactional
    public void save(Instructor instructor) {
        entityManager.persist(instructor);
    }
}
```
* **Main**
```
@SpringBootApplication
public class CruddemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(CruddemoApplication.class, args);
	}
	
	@Bean
	public CommandLineRunner commandLineRunner(AppDAO appDAO) {
		return runner -> {
			createInstructor(appDAO);
		};
	}

	private void createInstructor(AppDAO appDAO) {
		// create the instructor
		Instructor tempInstructor =
					new Instructor("Christy", "John", "christyjohn@christyjohn.com");

		// create the instructor detail
		InstructorDetail tempInstructorDetail =
				new InstructorDetail(
						"http://www.christyjohn.com/blog",
						"Programming!!!");
						
						// associate the objects
		tempInstructor.setInstructorDetail(tempInstructorDetail);

		// save the instructor
		//
		// NOTE: this will ALSO save the details object
		// because of CascadeType.ALL
		//
		System.out.println("Saving instructor: " + tempInstructor);
		appDAO.save(tempInstructor);

		System.out.println("Done!");
	}
}
```

2️⃣ **One-to-One - Bidirectional**

* Same ER diagram as above.
* **Entity**
Add the following to `InstructorDetail` class
```
@Entity
@Table(name="instructor_detail")
public class InstructorDetail {

	...

    // add @OneToOne annotation
    @OneToOne(mappedBy="instructorDetail", cascade = CascadeType.ALL)
    private Instructor instructor;
}
```
* **DAO**
```
public interface AppDAO {

    ...

    InstructorDetail findInstructorDetailById(int theId);
}
```
```
@Repository
public class AppDAOImpl implements AppDAO {

    private EntityManager entityManager;
	
	...
	
	@Override
    public InstructorDetail findInstructorDetailById(int id) {
        return entityManager.find(InstructorDetail.class, id);
    }
}
```
* **Main**
```
private void findInstructorDetail(AppDAO appDAO, int id) {

    InstructorDetail tempInstructorDetail = appDAO.findInstructorDetailById(id);

    // print the instructor detail
    System.out.println("tempInstructorDetail: " + tempInstructorDetail);

    // print the associated instructor
    System.out.println("the associated instructor: " + tempInstructorDetail.getInstructor());

    System.out.println("Done!");
}
```

### N.B ###
While using Lombok with hibernate, make sure to use `@Getter` and `@Setter` instead of `@Data`, as the `equals()` and `hashCode()` methods are known to create issues like looping calls in bidirectional mappings. Also implement overridden `toString()` method.

* **Cascade Delete**
```
@Repository
public class AppDAOImpl implements AppDAO {

    private EntityManager entityManager;
	
	...
	
	@Override
    @Transactional
    public void deleteInstructorDetailById(int id) {
        // retrieve instructor detail
        InstructorDetail tempInstructorDetail = entityManager.find(InstructorDetail.class, id);

        // remove the associated object reference
        // break bi-directional link
        //
        // tempInstructorDetail.getInstructor().setInstructorDetail(null);

        // delete the instructor detail
        entityManager.remove(tempInstructorDetail);
    }
}
```
* Uncomment `tempInstructorDetail.getInstructor().setInstructorDetail(null);` to delete instructor only and not instructor detail.

3️⃣ **One-to-Many - Bidirectional**

<img width="488" height="397" alt="One-to-Many" src="https://github.com/user-attachments/assets/9de1a836-cbd1-4152-a897-5b10e709e41c" />

* **Entities**
```
@Entity
@Table(name="course")
public class Course {
    ...
    @ManyToOne(cascade = {CascadeType.PERSIST, CascadeType.MERGE,
            CascadeType.DETACH, CascadeType.REFRESH})
    @JoinColumn(name="instructor_id")
    private Instructor instructor;
    ...
}
```
```
@Entity
@Table(name="instructor")
public class Instructor {
    ...
    @OneToMany(mappedBy = "instructor",
            cascade = {CascadeType.PERSIST, CascadeType.MERGE,
                    CascadeType.DETACH, CascadeType.REFRESH})
    private List<Course> courses;
    ...
}
```
### **Fetch Type - Eager vs Lazy** ###
* **Eager Loading**
    * Eager loading will load all dependent entities. Load instructor and all their courses at once.
* **Lazy Loading**
    * Lazy loading will load the main dependencies first, and load dependent entities on demand(lazy). However this requires an open Hibernate session. If session is closed, Hibernate will throw an exception.

**Default Fetch Types**
| **Mapping** | **Default Fetch Type** |
| :--- | :--- |
| **@OneToOne** | FetchType.EAGER |
| **@OneToMany** | FetchType.LAZY |
| **ManyToOne** | FetchType.EAGER |
| **ManyToMany** | FetchType.LAZY |

```
@OneToMany(mappedBy = "instructor",
            fetch = FetchType.EAGER,
            cascade = {CascadeType.PERSIST, CascadeType.MERGE,
                    CascadeType.DETACH, CascadeType.REFRESH})
private List<Course> courses;
```
* If you want to lazily load the OneToMany relation (which is default), you need to use the query.

* **Entity**
```
@Entity
public class Instructor {
    ...
    @OneToMany(mappedBy = "instructor",
            fetch = FetchType.LAZY, // by default Lazy, explicitly added for clarity
            cascade = {CascadeType.PERSIST, CascadeType.MERGE,
                    CascadeType.DETACH, CascadeType.REFRESH})
    private List<Course> courses;
```
* **DAO**
```
public class AppDAOImpl implements AppDAO {
    ...
    @Override
    public List<Course> findCoursesByInstructorId(int id) {
	// create query
	TypedQuery<Course> query = entityManager.createQuery(
			"from Course where instructor.id = :data", Course.class);
	query.setParameter("data", id);

	// execute query
	List<Course> courses = query.getResultList();

	return courses;
    }
}
```
* **Main**
```
@SpringBootApplication
public class CruddemoApplication {
    ...
    private void findCoursesForInstructor(AppDAO appDAO, int id) {
	System.out.println("Finding instructor id: " + id);
	Instructor tempInstructor = appDAO.findInstructorById(id);
	System.out.println("tempInstructor: " + tempInstructor);

	// find courses for instructor
	System.out.println("Finding courses for instructor id: " + id);
	List<Course> courses = appDAO.findCoursesByInstructorId(id);

	// associate the objects
	tempInstructor.setCourses(courses);
	System.out.println("the associated courses: " + tempInstructor.getCourses());
	System.out.println("Done!");
    }
}
```
### JOIN FETCH ###
The previous silution worked, but needed an extra query. We can do the same with a single query while keeping LAZY fetching.

* **TypedQuery in DAO (every thing else similar as above)**
```
// create query
TypedQuery<Instructor> query = entityManager.createQuery(
		"select i from Instructor i "
        	+ "JOIN FETCH i.courses "
		+ "JOIN FETCH i.instructorDetail "
		+ "where i.id = :data", Instructor.class
);
```
4️⃣ **OneToMany - Unidirectional**
<img width="497" height="522" alt="One-to-Many_Uni" src="https://github.com/user-attachments/assets/afea7a73-7b78-47bd-93dd-615b1fd6532c" />

* **Entities**
```
@Entity
@Table(name="review")
public class Review {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name="id")
    private int id;

    @Column(name = "comment")
    private String comment;
    ...
}
```
```
Entity
@Table(name="course")
public class Course {
    ...
    @OneToMany(fetch = FetchType.LAZY, cascade = CascadeType.ALL)
    @JoinColumn(name = "course_id")
    private List<Review> reviews; // here the owning side is Course, so it is added here.

    // add a convenience method
    public void addReview(Review theReview) {
	if (reviews == null) {
		reviews = new ArrayList<>();
	}
	reviews.add(theReview);
    }
    ...
}
```
* For delete course, we don't need to do any additional work as the `cascade = CascadeType.AL` is set for reviews in Course entity. We can add the method in main and call the old `deleteCoursebyId()` method.

 5️⃣ **ManyToMany**
<img width="833" height="404" alt="Many-To-Many" src="https://github.com/user-attachments/assets/b5c31d45-66c8-4bf3-8b7d-fa5cdc68ff66" />

**Scenario**
* A course can have many students.
* A student can have many courses.
* Need to track which student is in which course and vice-versa.
* **Join Table**
A table that provides a mapping between two tables. It has foreign keys for each table to define the mapping relationship. course_student is the join table in this case.
* `course_student` table - **PRIMARY KEY** (`course_id`, `student_id`), **FOREIGN KEY** (`course_id`) **REFERENCES** `'course' ('id'`, **FOREIGN KEY** (`student_id`) **REFERENCES** `'student' ('id')`

```
@Entity
@Table(name="course")
public class Course {

    ...
    
    @ManyToMany(fetch = FetchType.LAZY,
        cascade = {CascadeType.PERSIST, CascadeType.MERGE,
                CascadeType.DETACH, CascadeType.REFRESH})
    @JoinTable(
        name="course_student",
        joinColumns=@JoinColumn(name="course_id"),
        inverseJoinColumns=@JoinColumn(name="student_id")
        )
    private List<Student> students;

    // getters / setters
    
    ...

}
```
#### **More: @JoinTable** ####
* `@JoinTable` tells Hibernate
    * Look at the `course_id` column in **course_student** table
    * For the other side (inverse), look at the `student_id` column in the **course_student** table
    * Use this information to find relationship between course and students
### **More on "inverse"** ####
* In this context, we are defining the relationship in the **Course** class
* The **Student** class is on the "other side"... so it is considered the "inverse"
* "Inverse" refers to the "other side" of the relationship

```
@Entity
@Table(name="student")
public class Student {

    ...

    @ManyToMany(fetch = FetchType.LAZY,
        cascade = {CascadeType.PERSIST, CascadeType.MERGE,
                CascadeType.DETACH, CascadeType.REFRESH})
    @JoinTable(
        name="course_student",
        joinColumns=@JoinColumn(name="student_id"),
        inverseJoinColumns=@JoinColumn(name="course_id")
        )
    private<List> course;
 
    // getters / setters

    ...

}
```
#### **More: @JoinTable** ####
* `@JoinTable` tells Hibernate
    * Look at the `student_id` column in **course_student** table
    * For the other side (inverse), look at the `course_id` column in the **course_student** table
    * Use this information to find relationship between student and courses
### **More on "inverse"** ####
* In this context, we are defining the relationship in the **Student** class
* The **Course** class is on the "other side"... so it is considered the "inverse"
* "Inverse" refers to the "other side" of the relationship

### Real world Project Requirement ###
* If you delete a course, **DO NOT** delete the students
* If you delete a student **DO NOT** delete the course
* Cascading to handle cascading saves... but **NOT** deletes