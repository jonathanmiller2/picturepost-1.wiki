1. Make/save to the website files on the server
1. CD into ~/picturepost/bin on server
2. Run command: perl picpost redeploy

Running just "perl picpost" should give you a usage description with a list of options. Those options include:
  picpost setup            set up a picturepost site, run upgrade scripts, fix file permissions
  picpost redeploy         compile picturepost source code and redeploy to server
  picpost backup           backup picturepost database to data/backup.sql.gz
  picpost restore          drop picturepost database and import data/backup.sql.gz
  picpost clear_all_data   delete all data (posts, pictures, records in database)
  picpost sql              start up database shell as admin user
  picpost manage_user      create and modify picturepost users from the command line
  picpost delete_user      delete picturepost users and their associated data from the command line
  picpost maint            execute maintenance routines
