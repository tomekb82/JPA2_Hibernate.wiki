# Optimistic Locking

- not acquire a lock on the entity until the change is actually made to the database, usually
at the end of the transaction.

- When the data actually does get sent to the database to get updated at flush time or at the end of the
transaction, the entity lock is acquired and a check is made on the data in the database

# Pessimistic Locking

- Pessimistic locking implies obtaining a lock on one or more objects immediately, instead of
optimistically waiting until the commit phase and hoping that the data has not changed in the database
since it was last read in.

- A pessimistic lock is synchronous in that by the time the locking call returns, it is
guaranteed that the locked object will not be modified by another transaction until after the current
transaction completes and releases its lock