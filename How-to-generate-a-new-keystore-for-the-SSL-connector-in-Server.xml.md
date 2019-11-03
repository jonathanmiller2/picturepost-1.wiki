First, find your desired cert (.crt / .cer), your desired key (.key), and your desired CA Cert (.crt / .cer).  
(There are more possible file types, but on my machine they are .crt and .cer for the certs)

Create a pkcs12 keystore using the command:  
`openssl pkcs12 -export -in CERT -inkey KEY -out picpostkeystore.p12 -name picpost -CAfile CACERT`  
Replacing CERT, KEY, and CACERT, with their respective values.

Note:
The actual correct command MIGHT be  
`openssl pkcs12 -export -in CERT -inkey KEY -out picpostkeystore.p12 -name picpost -CAfile CACERT -chain`   
However, the chain option breaks for me and I have no idea how to fix it or what it does. I will have to do more experimentation to see if it's needed or not.  

Check your security.java file to ensure the default keystore type is correct (pkcs12). This is detailed in another wiki page.