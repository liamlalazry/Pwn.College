hacker@sql-playground~composite-conditions:~$
Connected!
hacker@sql-playground~reaching-your-limits:~$ select blob from payloads where blob like '%pwn%' limit 1;
bash: syntax error near unexpected token `from'
hacker@sql-playground~reaching-your-limits:~$ /challenge/sql
sql> select blob from payloads where blob like '%pwn%' limit 1;
Got 1 rows.
- {'blob': 'pwn.college{wMgxOY37G85Ti_RculIjLINekop.01NwgDNxwyMwkDM2EzW}'}
hacker@sql-playground~reaching-your-limits:~$
