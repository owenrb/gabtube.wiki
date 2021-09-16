You can setup your video server via Docker.

### Pre-requisite
1. Docker application installed in your PC
1. Get the Apache server image: `docker pull httpd`

### Steps
1. Create a local folder
1. Create a sub-folder and name it as "www"
1. Open a command prompt in the local folder (not in the sub-folder)
1. Run this command: `docker run -dit --name my-apache-app -p 80:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd:2.4`

### Verify
1. Create an index file in the "www" sub folder: `index.html`
1. Open the file for editing and add the following text: `<html><body><h1>Hello World!</h1></body></html>`
1. Save and close file
1. Open an internet browser and go to `http://localhost`
1. You should be able to see the headline: **Hello World!**
