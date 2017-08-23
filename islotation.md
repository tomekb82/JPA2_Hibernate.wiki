- Read uncommitted isolation—A system that permits dirty reads but not lost
updates operates in read uncommitted isolation. One transaction may not write
to a row if another uncommitted transaction has already written to it. Any transaction
may read any row, however. A DBMS may implement this isolation level
with exclusive write locks.

*read: not blocking, write: not blocking*

- Read committed isolation—A system that permits unrepeatable reads but not dirty
reads implements read committed isolation. A DBMS may achieve this by using
shared read locks and exclusive write locks. Reading transactions don’t block
other transactions from accessing a row, but an uncommitted writing transaction
blocks all other transactions from accessing the row.

*read: not blocking, write: blocking*

- Repeatable read isolation—A system operating in repeatable read isolation mode
permits neither unrepeatable reads nor dirty reads. Phantom reads may occur.
Reading transactions block writing transactions but not other reading transactions,
and writing transactions block all other transactions.


*read: blocking read, write: blocking*

- Serializable isolation—The strictest isolation, serializable, emulates serial execution,
as if transactions were executed one after another, rather than concurrently.
A DBMS may not implement serializable using only row-level locks. A
DBMS must instead provide some other mechanism that prevents a newly
inserted row from becoming visible to a transaction that has already executed a
query that would return the row. A crude mechanism is exclusively locking the
entire database table after a write, so no phantom reads can occur.


============================================

- Lost update: two transactions update the same data without isolation.
- Dirty read: transaction A reads uncommitted data from transaction B.
- Unrepeatable read: transaction A executes two non-repeatable reads.
- Last commit wins: transaction B overwrites changes made by A.
- Phantom read: transaction A reads new data in the second SELECT.