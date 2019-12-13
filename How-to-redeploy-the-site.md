MOST changes will be reflected in the site automatically, however, if you completely need to redeploy the site (most likely because something wrong has happened with the database), you can use this method.

1. Make/save to the website files on the server
1. CD into ~/picturepost/bin on server
2. Run command: perl picpost redeploy

<br />
<br />

Running just "perl picpost" should give you a usage description with a list of options. Those options include:  
  <p>picpost setup - set up a picturepost site, run upgrade scripts, fix file permissions</p>  
  <p>picpost redeploy - compile picturepost source code and redeploy to server</p>
  <p>picpost backup - backup picturepost database to data/backup.sql.gz</p>
  <p>picpost restore - drop picturepost database and import data/backup.sql.gz</p>
  <p>picpost clear_all_data - delete all data (posts, pictures, records in database)</p>
  <p>picpost sql - start up database shell as admin user</p>
  <p>picpost manage_user - create and modify picturepost users from the command line</p>
  <p>picpost delete_user - delete picturepost users and their associated data from the command line</p>
  <p>picpost maint - execute maintenance routines</p>