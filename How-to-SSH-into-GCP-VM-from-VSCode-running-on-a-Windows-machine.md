You will need the Google Cloud SDK on your local machine, specifically the `gcloud` command.  
You can get it here: https://cloud.google.com/sdk/docs/quickstart-windows  
You will also need Putty/PuttyGen  
https://www.puttygen.com/  
https://www.putty.org/  
You'll also need the Remote-SSH plugin on VSCode

https://cloud.google.com/compute/docs/instances/connecting-to-instance#store-host-key

Run in Google Cloud Console:  
`gcloud components update`  
`gcloud compute instances add-metadata [INSTANCE_NAME] --metadata enable-guest-attributes=TRUE`

Run in Windows:  
`gcloud compute ssh --project [PROJECT_ID] --zone [ZONE] [INSTANCE_NAME]`  

This should generate a private key on your machine in the ~/.ssh/ directory.  

Open up PuttyGen and click Load   
Find the PuTTY Private Key that the gcloud command generated. For me it was ~\\.ssh\google_compute_engine.ppk.   
Go to Conversions -> Export OpenSSH key. Name it whatever you want (no file extension).  

In VSCode, use f1 -> Remote-SSH: Connect to Host -> Add New SSH Host...  
Type in `ssh -v -i [PATH_TO_OPENSSH_KEY] [USERNAME]@[HOST]`

Host should be the external IP of the VM, and your username should be the user of your computer.

Use `sudo -i` to become root

Trying this tomorrow: https://cloud.google.com/compute/docs/instances/connecting-advanced#root