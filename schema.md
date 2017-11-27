Users

|column name|	|data type|	|details|
|------------|-|------------|-|---------|
|id|                |integer|     |not null, primary key|
|username|	    |string|      |not null, indexed|
|email|	            |string|      |not null, indexed, unique|
|password_digest|   |string|      |not null|
|session_token|	    |string|      |not null, indexed, unique|
|created_at|	    |datetime|	  |not null|
|updated_at|	    |datetime|	  |not null|

Books

|column name|	|data type|	|details|
|------------|-|------------|-|---------|
|id|	        |integer|	|not null, primary key|
|title|   	|string|	|not null, indexed|
|description|   |text|	        |not null|
|author|  	|string|	|not null|
|cover_img|  	|string|	|not null|
|created_at|	|datetime|	|not null|
|updated_at|	|datetime|	|not null|

Bookshelves

|column name|	|data type|	|details|
|------------|-|------------|-|---------|
|id|	        |integer|	|not null, primary key|
|user_id|   	|integer|	|not null, indexed|
|shelf_name|    |string|	|not null|
|created_at|	|datetime|	|not null|
|updated_at|	|datetime|	|not null|

Shelvings

|column name|	|data type|	|details|
|------------|-|------------|-|---------|
|id|	        |integer|	|not null, primary key|
|book_id|   	|integer|	|not null, indexed|
|shelf_id|      |integer|	|not null, indexed|
|created_at|	|datetime|	|not null|
|updated_at|	|datetime|	|not null|

Reviews

|column name|	|data type|	|details|
|------------|-|------------|-|---------|
|id|	        |integer|	|not null, primary key|
|book_id| 	|integer|	|not null, indexed|
|user_id| 	|integer|	|not null, indexed|
|body|  	|text|  	|not null|
|created_at|	|datetime|	|not null|
|updated_at|	|datetime|	|not null|