Go to picturepost directory  
`cd opt/picturepost`  

Get latest database backup and data files  
`nohup rsync -av picturepost-ou@picturepost.unh.edu:picturepost/data/ data/` 

If it says "DETAIL:  There is 1 other session using the database.", run this to terminate all other sessions  
`psql -U dbuser -d picturepost -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE pid <> pg_backend_pid() AND datname = 'picturepost';"`  

Import database  
`bin/picpost restore`  

Run setup to fix file permissions, recompile code, redeploy tomcat app  
`sudo bin/picpost setup`  
