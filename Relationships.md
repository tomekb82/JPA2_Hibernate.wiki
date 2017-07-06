
# general - @JoinColumn

- In almost every relationship, independent of source and target sides, one of the two sides will
have the join column in its table. That side is called the owning side or the owner of the relationship.
The side that does not have the join column is called the non-owning or inverse side.
- Ownership is important for mapping because the physical annotations that define the mappings to
the columns in the database (for example, @JoinColumn) are always defined on the owning side of the
relationship. If they are not there, the values are defaulted from the perspective of the attribute on the
owning side.

# Many-to-One
- Many-to-one mappings are always on the owning side of a relationship, so if there is a
@JoinColumn to be found in the relationship that has a many-to-one side, that is where it will be located.
To specify the name of the join column, the name element is used. For example, the
@JoinColumn(name="DEPT_ID") annotation means that the DEPT_ID column in the source entity table is
the foreign key to the target entity table, whatever the target entity of the relationship happens to be.
```
@Entity
public class Employee {
@Id private int id;
@ManyToOne
@JoinColumn(name="DEPT_ID")
private Department department;
// ...
}
```

## bidirectional - changes in ont-to-many side

- mappedBy nedded
```
@Entity
public class Department {
@Id private int id;
private String name;
@OneToMany(mappedBy="department")
private Collection<Employee> employees;
// ...
}
```

There are two important points to remember when defining bidirectional one-to-many (or
many-to-one) relationships:
- The many-to-one side is the owning side, so the join column is defined on that
side.
-  The one-to-many mapping is the inverse side, so the mappedBy element must be
used.

# One-to-One

-one-to-one mappings are almost the same as many-to-one mappings except that
only one instance of the source entity can refer to the same target entity instance. In other words, the
target entity instance is not shared among the source entity instances

```
@Entity
public class Employee {
@Id private int id;
private String name;
@OneToOne
@JoinColumn(name="PSPACE_ID")
private ParkingSpace parkingSpace;
// ...
}
```
## bidirectional One-to-one (mapped by)

- This is achieved by adding the @OneToOne relationship annotation on the employee field. As part of the annotation, we must add a mappedBy element to indicate that the owning side is the Employee, not the ParkingSpace. Because
ParkingSpace is the inverse side of the relationship, it does not have to supply the join column
information.

- The mappedBy element in the one-to-one mapping of the employee attribute of ParkingSpace is
needed to refer to the parkingSpace attribute in the Employee class. The value of mappedBy is the name of
the attribute in the owning entity that points back to the inverse entity.
The two rules, then, for bidirectional one-to-one associations are the following:

-- The @JoinColumn annotation goes on the mapping of the entity that is mapped to
the table containing the join column, or the owner of the relationship. This might
be on either side of the association.

-- The mappedBy element should be specified in the @OneToOne annotation in the
entity that does not define a join column, or the inverse side of the relationship.
It would not be legal to have a bidirectional association that had mappedBy on both sides, just as it
would be incorrect to not have it on either side. The difference is that if it were absent on both sides of
the relationship, the provider would treat each side as an independent unidirectional relationship.
This would be fine except that it would assume that each side was the owner and that each had a join
column.

```
@Entity
public class ParkingSpace {
@Id private int id;
private int lot;
private String location;
@OneToOne(mappedBy="parkingSpace")
private Employee employee;
// ...
}
```

# Many-to-Many

- there are no join columns on either side of the relationship. You will
see in the next section that the only way to implement a many-to-many relationship is with a separate
join table.

- The consequence of not having any join columns in either of the entity tables is that there is
no way to determine which side is the owner of the relationship. Because every bidirectional
relationship has to have both an owning side and an inverse side, we must pick one of the two entities
to be the owner. In this example, we picked Employee to be owner of the relationship, but we could have
just as easily picked Project instead. As in every other bidirectional relationship, the inverse side must
use the mappedBy element to identify the owning attribute.

```
@Entity
public class Employee {
@Id private int id;
private String name;
@ManyToMany
private Collection<Project> projects;
// ...
}
@Entity
public class Project {
@Id private int id;
private String name;
@ManyToMany(mappedBy="projects")
private Collection<Employee> employees;
// ...
}
```

### @JoinTable

- A join table consists simply of two foreign key or join columns to refer to each of the two entity
types in the relationship. A collection of entities is then mapped as multiple rows in the table, each of
which associates one entity with another

- columns in the join table are distinguished by means of the owning and inverse sides. The join
column to the owning side is described in the joinColumns element, while the join column to the
inverse side is specified by the inverseJoinColumns element

```
@Entity
public class Employee {
@Id private int id;
private String name;
@ManyToMany
@JoinTable(name="EMP_PROJ",
joinColumns=@JoinColumn(name="EMP_ID"),
inverseJoinColumns=@JoinColumn(name="PROJ_ID"))
private Collection<Project> projects;
// ...
}
```



