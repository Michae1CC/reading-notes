
`VACUUM` reclaims storage occupied by dead tuples. In normal PostgresSQL operation, tuples are deleted or obsoleted by an update are not physically removed from their table; they remain present until a `VACUUM` is done.

`VACUUM ANALYZE` performs a VACUUM and then an `ANALYZE` for each selected table. This is a handy combination form for routine maintenance scripts.

Plain `VACUUM` simply reclaims space and makes it available for re-use. This form of the command can operate in parallel with normal reading and writing of the table, as an exclusive lock is not obtained. However, extra space is not returned to the operating system; it's just kept available for re-use within the same table. It also allows us to leverage multiple CPUs in order to process indexes. This feature is known as parallel vacuum