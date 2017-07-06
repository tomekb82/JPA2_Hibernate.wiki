


Employee emp = em.find(Employee.class, 100);

local cache
- The first thing that happens is that the client looks in its local cache for the employee and finds that
it doesn’t have that Employee instance with id 100.

first level cache (persistent context, entity menager)
- It then issues the find() call on the entity manager.
The entity manager will likely have a persistence context associated with it, so it checks in its persistence
context for the entity of type Employee with id 100. If the entity exists in the persistence context, the
managed instance is returned. 

shared cache(second level cache, entity manger factory)
- If it does not exist or no persistence context had yet been associated with
the entity manager, the entity manager goes to the factory to see if the shared cache has the entity
instance. If it does, a new Employee instance with id 100 is created from the shared one and inserted into
the persistence context, and the new managed instance is returned to the caller. 

table/column caching (jdbc driver cache)
- If it is not in the shared
cache, an SQL query is generated to select the entity from the database. The JDBC driver may have some
data cached, so it could short-circuit the select clause and return at least part of the needed data. The
resulting query data is then composed into an object and passed back. That object is inserted into the
shared entity manager factory cache, and a new instance copy of it is created and inserted into the
persistence context to be managed. That entity instance is finally returned to the client application for
the client to cache, if it is so inclined.