
hacker@sql-playground~querying-metadata:~$ /challenge/sql
sql> select tbl_name from sqlite_master;
Got 1 rows.
- {'tbl_name': 'XgHoiDVW'}
sql> select record from XgHoiDVW;
Got 1 rows.
- {'record': 'pwn.college{8LOG-t_hmCLl0536NPdHCqULVx6.0FOwgDNxwyMwkDM2EzW}'}
hacker@sql-playground~querying-metadata:~$
