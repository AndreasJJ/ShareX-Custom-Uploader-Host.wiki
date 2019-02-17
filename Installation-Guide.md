# Server Installation For Ubuntu Bionic Beaver
* ```sudo apt ```
* ```sudo apt install python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools```
* ```sudo apt install python3-venv```
* ```sudo apt-get install nginx```

# Application Installation
Make sure you are in your home directory
* ```mkdir yourUsername``` (If it doesnt exist)
* ```cd yourUsername```
* ```python3.6 -m venv newFolderName```
* ```source newFolderName/bin/activate```
* ```pip install wheel```
* ```pip install uwsgi flask```
* ```pip install Flask-Migrate```
* ```pip install flask_login```
* ```pip install Flask-SQLAlchemy```
* ```pip install shortuuid```[Git Repo](https://github.com/skorokithakis/shortuuid)
* Download the application files from the repo and put them into newFolderName

## Application Configuration
* Go to \_\_init\_\_.py
* Change app.secret_key to your own private key

# Server Configuration
## Creating a systemd Unit File
* ```sudo nano /etc/systemd/system/newFolderName.service```

```
[Unit]
Description=uWSGI instance to serve newFolderName
After=network.target

[Service]
User=root
Group=www-data
WorkingDirectory=/home/yourUsername/newFolderName
Environment="PATH=/home/yourUsername/newFolderName/bin"
ExecStart=/home/yourUsername/newFolderName/bin/uwsgi --ini newFolderName.ini

[Install]
WantedBy=multi-user.target
```

* ```sudo systemctl start newFolderName```
* ```sudo systemctl enable newFolderName```
* You can check the status of it with ```sudo systemctl status newFolderName```

## Configuring Nginx to Proxy Requests
* ```sudo nano /etc/nginx/sites-available/newFolderName```

```
server {
    listen 80;
    server_name your_domain www.your_domain;

    location / {
        include uwsgi_params;
        uwsgi_pass unix:/home/yourUsername/newFolderName/newFolderName.sock;
    }
}
```
* ```sudo ln -s /etc/nginx/sites-available/newFolderName /etc/nginx/sites-enabled```

## Setting Nginx unpload limit
* Nano /etc/nginx/nginx.conf
```
http {
    ...
    client_max_body_size 200M;
}    
```
* ```sudo nginx -t``` to check for syntax errors
* ```sudo systemctl restart nginx```
* ```sudo ufw allow 'Nginx Full'```

## SSL Certificate and HTTPS support
* ```sudo add-apt-repository ppa:certbot/certbot```
* ```sudo apt install python-certbot-nginx```
* ```sudo certbot --nginx -d your_domain -d www.your_domain```
* Click 2 and press enter.
* ```sudo ufw delete allow 'Nginx HTTP'```

# Sources
* https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-uswgi-and-nginx-on-ubuntu-18-04
