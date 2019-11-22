https://cloud.google.com/compute/docs/instances/connecting-advanced#thirdpartytools

Run ON LOCAL MACHINE:
gcloud beta compute --project "picturepost-freshinstall" ssh --zone "us-central1-a" "picture-post-fresh-2"

Run on VS CODE:
ssh -i [PATH_TO_PRIVATE_KEY] [USERNAME]@[EXTERNAL_IP_ADDRESS]