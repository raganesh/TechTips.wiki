Source: http://docs.gae-init.appspot.com/howto/#letsencrypt

Assuming the certificates are created to protect `api.tavanai.net` with SSL. 

Use the [Google Cloud Shell](https://cloud.google.com/cloud-shell/docs/) to execute the following docker command:

`docker run -it -p 443:443 -p 80:80 -v "$(pwd)/ssl-keys:/etc/letsencrypt" quay.io/letsencrypt/letsencrypt:latest -a manual certainly`

Change port numbers if a conflict is reported. Provide appropriate responses to the prompts.

The final prompt will appear like something this:

`Make sure your web server displays the following content at`

`http://api.ravindranfamily.net/.well-known/acme-challenge/g0b-ZNXmzHY1JvuYE05bKyEIt3wFzXEyyg8rxLQriAk before continuing:`

`g0b-ZNXmzHY1JvuYE05bKyEIt3wFzXEyyg8rxLQriAk.RydCvE2f89vgpn6rTbJCCQLHIMUshmCD92VdfijQCaw`

Configure a service running at `http://api.tavanai.net` to listen for the URL path `.well-known/acme-challenge/g0b-ZNXmzHY1JvuYE05bKyEIt3wFzXEyyg8rxLQriAk` and respond with `g0b-ZNXmzHY1JvuYE05bKyEIt3wFzXEyyg8rxLQriAk.RydCvE2f89vgpn6rTbJCCQLHIMUshmCD92VdfijQCaw`.

Deploy the service, ensure it is running and continue with the final prompt.

The certificates will be downloaded to the folder `~/ssl-keys/live/api.tavanai.net/`

Before upload to App Engine, convert the private key to a compatible format by issuing the following command:

`sudo openssl rsa -inform pem -in ~/ssl-keys/live/api.tavanai.net/privkey.pem -outform pem > ~/privkey_fixed.pem`

Then copy the contents of the two pem files and paste them into the App Engine settings for SSL certificates:

`sudo cat ~/ssl-keys/live/api.tavanai.net/cert.pem` 

`sudo cat ~/privkey_fixed.pem`

Choose the _Custom domains_ with which the certificate is to be used.