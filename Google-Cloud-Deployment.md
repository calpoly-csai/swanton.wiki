# Poppy
For the web-based [Poppy Chatbot](https://swantonpoppy.org), we have four docker containers running using docker-compose. These are defined in [docker-compose.yml](https://github.com/calpoly-csai/swanton/blob/master/rasa-1.x/docker-compose.yml). All incoming requests are routed through NGINX, which if you're not on HTTPS, upgrades your requests to HTTPS, and routes requests to the correct container.

The GCP instance has a cronjob on boot to start the chatbot:
```
@reboot /root/swanton/rasa-1.x/start-ssl.sh 2>&1 >> /var/log/cron.log
```


## Rasa
Rasa contains the main logic for answering questions. This uses [Rasa](https://github.com/RasaHQ/rasa), an open-source chatbot software. This actually does the answering of questions. On GCP, it runs on port 5005.

## NGINX
NGINX handles incoming requests from the internet, and routes them to the correct container. It redirects http requests to https, and handles authentication with letsencrypt for SSL certificate renewal. Its configuration lives [here](https://github.com/calpoly-csai/swanton/tree/master/rasa-1.x/nginx-conf).

NGINX also serves compiled react code from `/var/www/html`. Right now, this is updated manually; builds from the chatbot are manually executed, and the compiled js/html/css is copied there.

## cerbot
[Certbot](https://github.com/certbot/certbot) is made by the EFF, and handles requesting/updating certificates from letsencrypt. Letsencrypt is a non-profit offering free SSL certificates, and is used by a ton of projects.

## flask
Flask is a python module for running a webserver. We use this for handling feedback from the webUI, and pushing it to a google spreadsheet.


# Updating code on Google Cloud

## Chatbot Code
Clone the [chatbot](https://github.com/calpoly-csai/swanton-chat-bot), and run `npm install`. Then run `npm run build`, then run `cp ./build/ /var/www/html`. The chatbot site will now be updated, no need to restart anything. You may need to reload without cache (ctrl+shift+r / cmd + shift + r) to clear your browser cache.

## Rasa/backend code
Navigate to /root/swanton/, run `git pull`, then reboot the server.
