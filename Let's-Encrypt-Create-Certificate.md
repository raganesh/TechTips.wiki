Source: http://docs.gae-init.appspot.com/howto/#letsencrypt

Use the [Google Cloud Shell](https://cloud.google.com/cloud-shell/docs/) to execute the following docker command:

`docker run -it -p 443:443 -p 80:80 -v "$(pwd)/ssl-keys:/etc/letsencrypt" quay.io/letsencrypt/letsencrypt:latest -a manual certainly`

Change port numbers if a conflict is reported.

Provide appropriate responses to the prompts.

If the URL specified was `api.tavanai.net`, the certificates will be downloaded to the folder `~/ssl-keys/live/api.tavanai.net/`
