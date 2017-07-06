# Single-Table Strategy

- The most common and performant way of storing the state of multiple classes is to define a single table
to contain a superset of all the possible state in any of the entity classes

- It has the consequence that, for any given table row representing an instance of a concrete class, there may be columns that do not have values because they apply only to a sibling class in the hierarchy.

- columns mapped to concrete subclass state should be nullable, which is normally not a big issue but could be a problem for some database administrators.

- tends to be more wasteful of database tablespace, but it does offer peak performance for both polymorphic queries and write operations

- The SQL that is needed to issue these operations is simple, optimized, and does not require joining

```
@Entity
@Inheritance(strategy=InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name="EMP_TYPE")
public abstract class Employee { ... }

@MappedSuperclass
public abstract class CompanyEmployee extends Employee { ... }

@Entity
@DiscriminatorValue("FTEmp")
public class FullTimeEmployee extends CompanyEmployee { ... }

@Entity(name=“PTEmp”)
public class PartTimeEmployee extends CompanyEmployee { ... }

```


# Joined Strategy

- intuitive and efficient in terms of data storage, the joining that it
requires makes it somewhat expensive to use when hierarchies are deep or wide.
The deeper thehierarchy the more joins it will take to assemble instances of the concrete entity at the bottom. The
broader the hierarchy the more joins it will take to query across an entity superclass.

```
@Entity
@Table(name="EMP")
@Inheritance(strategy=InheritanceType.JOINED)
@DiscriminatorColumn(name="EMP_TYPE", discriminatorType=DiscriminatorType.INTEGER)
public abstract class Employee { ... }

@MappedSuperclass
public abstract class CompanyEmployee extends Employee { ... }
@Entity
@Table(name="FT_EMP")
@DiscriminatorValue("2")
public class FullTimeEmployee extends CompanyEmployee { ... }
@Entity
@Table(name="PT_EMP")
@DiscriminatorValue("3")
public class PartTimeEmployee extends CompanyEmployee { ... }

```

# Table-per-Concrete-Class Strategy

- maps each concrete entity class and all its inherited state to a separate table.

- The negative side of using this strategy is that it makes polymorphic querying across a class
hierarchy more expensive than the other strategies.
The problem is that it must either issue multiple
separate queries across each of the subclass tables, or query across all of them using a UNION operation,
which is generally regarded as being expensive when lots of data is involved

- Subclasses of the concrete classes will have to
store the inherited fields in their own tables, along with their own defined fields.


```
@Entity
@Inheritance(strategy=InheritanceType.TABLE_PER_CLASS)
public abstract class Employee {
@Id private int id;
private String name;
@Temporal(TemporalType.DATE)
@Column(name="S_DATE")
private Date startDate;
// ...
}
```