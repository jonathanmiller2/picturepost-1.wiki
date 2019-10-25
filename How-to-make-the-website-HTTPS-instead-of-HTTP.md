Making a secure website requires an SSL certificate so the requester can verify that the website they're getting is the website they are expecting.

An SSL certificate is requests via this link:
https://ouitservices.service-now.com/ess_portal/main_content.do?sysparm_content_url=catalog_custom.do

It will require something called a CSR, which you have to generate on the server itself. For Tomcat, this can be done by SSH'ing into the server and running this command:  
`keytool -genkey -keyalg RSA -keysize 2048 -keystore domain.keystore`

It will have you answer some questions, make sure you enter a general password that you can remember, you will need it for the next step.

Now, to actually generate the text of the CSR, you run this command:    
`keytool -certreq -keyalg RSA -file domain.csr -keystore domain.keystore`

The CSR was generated for me in the directory /etc/pki/tls/certs/picturepost.ou.edu.csr, which i found using `locate csr`

I figured this steps out using this tutorial: https://support.comodo.com/index.php?/Knowledgebase/Article/View/90/19/csr-generation-java-based-web-servers-tomcat-using-keytool

I received the certificate and tried adding it to the keystore. I have no idea if it worked.

I then went to /etc/tomcat/server.xml uncommented lines 87-90 which is the SSL connector. Still trying to figure out if this worked.
