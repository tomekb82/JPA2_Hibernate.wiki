- collections of embeddable and basic
types are not relationships; they are simply collections of elements that are thus called element
collections. Relationships define associations between independent entities, whereas element
collections contain objects that are dependent upon the referencing entity, and can be retrieved only
through the entity that contains them.
 

```
@Embeddable
public class VacationEntry {
@Temporal(TemporalType.DATE)
private Calendar startDate;
@Column(name="DAYS")
private int daysTaken;
// …
}

@Entity
public class Employee {
@Id private int id;
private String name;
private long salary;
// ...
@ElementCollection(targetClass=VacationEntry.class)
private Collection vacationBookings;
@ElementCollection
private Set<String> nickNames;
// ...
}
```