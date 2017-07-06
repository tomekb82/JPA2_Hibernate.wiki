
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

This is achieved by adding the @OneToOne relationship annotation on the employee field. As part of the annotation, we must add a mappedBy element to indicate that the owning side is the Employee, not the ParkingSpace. Because
ParkingSpace is the inverse side of the relationship, it does not have to supply the join column
information.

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
