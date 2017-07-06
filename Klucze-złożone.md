```
@Embeddable
public class EmployeeId {
private String country;
@Column(name="EMP_ID")
private int id;
public EmployeeId() {}
public EmployeeId(String country, int id) {
this.country = country;
this.id = id;
}
// ...
}



@Entity
public class Employee {
@EmbeddedId private EmployeeId id;
private String name;
private long salary;
public Employee() {}
public Employee(String country, int id) {
this.id = new EmployeeId(country, id);
}
public String getCountry() { return id.getCountry(); }
public int getId() { return id.getId(); }
// ...
}
```

- Referencing an Embedded Id Class in a Query

```
public Employee findEmployee(String country, int id) {
return (Employee)
em.createQuery("SELECT e " +
"FROM Employee e " +
"WHERE e.id.country = ?1 AND e.id.id = ?2")
.setParameter(1, country)
.setParameter(2, id)
.getSingleResult();
}

```