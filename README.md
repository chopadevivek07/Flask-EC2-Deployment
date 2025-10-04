# Flask-EC2-Deployment

A simple Flask app ready for production deployment on **AWS EC2** using **Gunicorn + Nginx**.

---

## 🔹 Project Structure


- flask-ec2-app/
- │── app.py
- │── requirements.txt
- │── templates/
- │ └── index.html
- │── README.md

# 🔹 Step 2: Create Virtual Environment

- python3 -m venv venv
- source venv/bin/activate

![](/images/Screenshot%20(389).png)

# 🔹 Step 3: Install Dependencies

- pip install -r requirements.txt

![](/images/Screenshot%20(390).png)
 
 # 🔹 Step 4: Test Flask App Locally

 - export FLASK_APP=app.py
- export FLASK_ENV=development
- flask run --host=0.0.0.0 --port=5000

![](/images/Screenshot%20(385).png)
![](/images/Screenshot%20(386).png)
![](/images/Screenshot%20(391).png)

# 🔹 Step 5: Install Gunicorn

- pip install gunicorn



# 🔹 Step 6: Test Gunicorn

- gunicorn --bind 0.0.0.0:8000 app:app --log-level debug


# 🔹 Step 7: Create Gunicorn Systemd Service

- sudo nano /etc/systemd/system/flaskapp.service

[Unit]
Description=Gunicorn instance for Flask app
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/flask-ec2-app
Environment="PATH=/home/ubuntu/flask-ec2-app/venv/bin"
ExecStart=/home/ubuntu/flask-ec2-app/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:8000 app:app

[Install]
WantedBy=multi-user.target
 
![](/images/Screenshot%20(393).png)

 - Enable & start service:

- sudo systemctl daemon-reload
- sudo systemctl start flaskapp
- sudo systemctl enable flaskapp
- sudo systemctl status flaskapp

![](/images/Screenshot%20(392).png)


# 🔹 Step 8: Configure Nginx

- sudo nano /etc/nginx/sites-available/flaskapp
 

 server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}


- Enable site & restart Nginx:

- sudo rm /etc/nginx/sites-enabled/default
- sudo ln -s /etc/nginx/sites-available/flaskapp /etc/nginx/sites-enabled
- sudo nginx -t
- sudo systemctl restart nginx


## ✅ Congratulations

Your Flask app is now fully deployed on AWS EC2 with Gunicorn + Nginx.
You can now add your own templates, routes, and expand the project as needed.


