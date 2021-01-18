Для анализа производительности SQL Server можно использовать **sys.dm_os_performance_counters**:
```sql
SELECT * FROM sys.dm_os_performance_counters
WHERE object_name = 'SQLServer:SQL Statistics'
ORDER BY counter_name
GO
```
Важный параметры анализа производительности (согласно рекомендациям из книги ** Pro SQL Server On Linux**, Chapter 9, Using DMVs to Monitor Performance, p. 479):
| object_name | counter_name | description |
|-------------|--------------|-------------|
| SQLServer:SQL Statistics | Batch Requests/Sec | Rate of T-SQL batches executed on SQL Server |
| SQLServer:Memory | Manager | Total Server | Memory (KB) The total amount of memory allocated by the SQL Server engine |
| SQLServer:Wait Statistics | All counters | This allows you to track the major categories from dm_os_wait_stats |
| SQLServer:General Statistics | User Connections | The current number of active users connected to SQL Server |
| SQLServer:SQL Errors | All counters | I had to choose only 5, so why not monitor the total number of errors. A huge spike may indicate a severe SQL Server or application problem. |
