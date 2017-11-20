users

column name	data type	details
id	        integer	        not null, primary key
username	string	        not null, indexed
email	        string	        not null, indexed, unique
password_digest	string	        not null
session_token	string	        not null, indexed, unique
created_at	datetime	not null
updated_at	datetime	not null

books

column name	data type	details
id	        integer	        not null, primary key
bookname	string	        not null, indexed
genre	        string	        not null
author_id	integer	        not null
created_at	datetime	not null
updated_at	datetime	not null

reviews

column name	data type	details
id	        integer	        not null, primary key
book_id 	string	        not null, indexed
user_id 	integer	        not null
created_at	datetime	not null
updated_at	datetime	not null