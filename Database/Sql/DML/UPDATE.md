#db #sql[[SQL Command Types|DML Type]]
https://www.youtube.com/watch?v=SSKVgrwhzus&list=PLNcg_FV9n7qZY_2eAtUzEUulNjTJREhQe

Modify existing rows
```sql
UPDATE table_name
SET colX = valX, colY = valY, ... -- new values
WHERE condition;
```

>Rmk: Without WHERE: updates ALL rows => **Best practice:** comment out UPDATE + SET, run SELECT, confirm rows, then run UPDATE. Also watch output: "N rows affected"