```
SELECT e
FROM Employee e
WHERE e.name = 'John Smith'
```
And here is the equivalent query constructed using the criteria API:
```
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Employee> c = cb.createQuery(Employee.class);
Root<Employee> emp = c.from(Employee.class);
c.select(emp)
.where(cb.equal(emp.get("name"), "John Smith"));
```