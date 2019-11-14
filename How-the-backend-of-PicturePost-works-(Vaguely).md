The config files for the backend:  
Apache: /opt/picturepost/conf/apache/apache.conf  
Tomcat: /etc/tomcat/server.xml  
Certs: /etc/pki/tls/PICPOST-CERTS-###  

How Requests are Handled:  
Step 1: A request is made to the website

Step 2: An Apache VirtualHost listens for, and starts handling, that request.

Step 3: The VirtualHost performs the specified operations on/modifications to the request

Step 4: The VirtualHost acts as a [reverse proxy](https://httpd.apache.org/docs/2.4/mod/mod_proxy.html) and emulates a client request to a Tomcat Connector.

Step 5: The Tomcat Connector handles the request however it is specified, and returns the page that was requested.

Step 6: The Apache reverse proxy reroutes the response back to the original requester.


This is important to understand because recently (November 2019) I changed the Tomcat Connector that was previously used for the Proxy connection, and it broke the site. I set the Connector to redirect to a different Connector that is secured using SSL. However, this has screwed with Apache's proxy connection. For whatever reason, the "Alias"es in Apache's VirtualHost aren't working anymore.  
I'm still bashing my head against this problem, so none of this is certain. Hopefully I will remember to edit this if anything is wrong though.