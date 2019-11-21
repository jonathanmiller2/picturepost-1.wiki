1  ls
    2  cd ..
    3  cd /
    4  sudo yum update
    5  sudo yum upgrade
    6  sudo yum update
    7  sudo yum install -y httpd
   10  sudo systemctl start httpd
   11  sudo systemctl status httpd
   12  curl localhost
   13  cd /
   15  sudo mkdir SELFSIGNEDCERTS
   16  cd SELFSIGNEDCERTS/
   18  sudo openssl genrsa -out ca.key 2048
   19  openssl req –new cd–key ca.key –out ca.cs
   21  rm -a
   22  pwd
   23  ls
   24  rm ca.key 
   25  sudo rm ca.key 
   30  sudo openssl req -new -newkey rsa:2048 -nodes -keyout server.key -out server.csr
   33  sudo openssl x509 -req -days 1000 -in server.csr -signkey server.key -out server.crt
   35  cd ..
   36  pushd /etc/httpd/
   37  ls
   38  cd conf.d
   39  ls
   40  cd ..
   41  cd conf
   42  ls
   43  nano toast.conf
   44  sudo yum install -y nano
   45  nano toast.conf