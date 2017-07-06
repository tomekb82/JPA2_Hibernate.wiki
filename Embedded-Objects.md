
- An embedded object is one that is dependent on an entity for its identity. It has no identity of its own,
but is merely part of the entity state that has been carved off and stored in a separate Java object
hanging off of the entity. In Java, embedded objects appear similar to relationships in that they are
referenced by an entity and appear in the Java sense to be the target of an association. In the database,
however, the state of the embedded object is stored with the rest of the entity state in the

```
@Embeddable @Access(AccessType.FIELD)
public class Address {
private String street;
private String city;
private String state;
@Column(name="ZIP_CODE")
private String zip;
// ...
}

@Entity
public class Employee {
@Id private int id;
private String name;
private long salary;
@Embedded private Address address;
// ...
}
```