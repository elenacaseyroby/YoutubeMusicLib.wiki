1. Download repo to local folder
2. Download mysql to your computer and run sql in youtubelib_db.sql to create & fill database. Name your database "youtubelib".
3. Make sure app/models.py has the following line set to include your local mysql username and password (you should have set this up when you downloaded mysql.  If you didn't then it will be the default mysql username and password which I believe is "root" and "root":
```
engine = create_engine('mysql+pymysql://[username here]:[password here]@127.0.0.1:3306/youtubelib', convert_unicode=True, echo=False)
```
Note, default port might not be "3306" if you are using a non-mac. If so, you'll need to change that as well.
4. In terminal, change directories to  project folder and run the following to start local server 
```
. venv/bin/activate
```
```
python run.py
```
5. Go to http://localhost:5000/ to see if everything is working.

Let me know if you have issues setting up your environment and I'm happy to help ya get things working :)