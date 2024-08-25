# Messaging Queue Integration
# Setting Up Supervisor

## Installing Supervisor

`sudo apt install supervisor -y`

## Creating Configuration Files for the Workers

`cd /etc/supervisor/conf.d`
`sudo touch boilerplate-be-staging.conf delve-be-dev.conf
` sudo touch `delve-be-dev.conf`

![evidence1](https://github.com/user-attachments/assets/e95a678a-f329-48eb-8632-57e36b438b38)

## Edit the Configuration Files

- Specify the worker settings for both the main and staging environments.

`sudo nano boilerplate-be-staging.conf`
`sudo nano delve-be-dev.conf`

Add the following contents

# Add the following content for the main or staging environment
#This is an example of the delve-be-dev.conf file
```
[program:delve-be-dev]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/delve-be/dev/artisan queue:work
autostart=true
autorestart=true
startsecs=10
startretries=10
stopasgroup=true
killasgroup=true
user=root
numprocs=3
redirect_stderr=true
stdout_logfile=/var/log/delve-be-dev.log
stopwaitsecs=3600
```

![evi4](https://github.com/user-attachments/assets/5067afb4-c48b-4b99-a631-e428d0d94a79)

[program]: Defines the program name.
- process_name: Sets the naming pattern for the worker processes.

- command: Specifies the command to run the worker.

- autostart and autorestart: Ensure that the worker starts automatically and restarts if it fails.

- startsecs and startretries: Define how long to wait before considering the worker started and how many times to retry starting it.

- user: Specifies the user under which the worker runs.

- redirect_stderr and stdout_logfile: Handle logging for the worker processes.

Update Supervisor
```
sudo supervisorctl reread # Tells Supervisor to re-read its configuration files
sudo supervisorctl update # Applies the new configurations, making the workers ready to run.
```

Starting Workers
```
sudo supervisorctl start delve-be-dev.conf
sudo supervisorctl start delve-be-dev.conf
```


