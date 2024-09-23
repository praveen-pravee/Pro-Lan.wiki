# Welcome to the Pro-Lan wiki!
## Django 
# Model
<p>
Now we will see how Django allows us to work with data, without having to change or upload files in the process. In Django, data is created in objects, called Models, and is actually tables in a database. <br>
To create a model, navigate to the models.py file in the [created] folder. Open it, and add a Member table by creating a Member class, and describe the table fields in it:
</p>

<br>
<code>from django.db import models</code>
<code>class Member(models.Model):</code>
<code>firstname = models.CharField(max_length=255)</code>
<code>lastname = models.CharField(max_length=255)</code>
<br>

<p>
The first field, firstname, is a Text field, and will contain the first name of the members.
The second field, lastname, is also a Text field, with the member's last name.
Both firstname and lastname is set up to have a maximum of 255 characters.
</p>

<br>
## Already Database is there! So
### Migrate

<p>Now when we have described a Model in the models.py file, we must run a command to actually create the table in the database. <br>
Navigate to the [project root] and run this command:

<br>
<code>py manage.py makemigrations members</code>
<br>
