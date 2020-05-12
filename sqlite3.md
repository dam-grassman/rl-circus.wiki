# SQLite3

Tutorial : 
https://www.sqlitetutorial.net/sqlite-tutorial/sqlite-show-tables/

Open database via terminal and get table names : 

```cmd
sqlite database.db
sqlite> .tables
```

## Python

Idea : connect to the database with `sqlite3` package and then use pandas to make queries

```python
import sqlite3
connector = sqlite3.connect('/home/damso/Desktop/dbVM.sqlite3') 

import pandas as pd
df = pd.read_sql_query("select * from human_feedback_api_clip", connector)
df.head()
```