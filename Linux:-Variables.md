If you use the script **one_click.sh** like

```
bash one_click.sh build=true  latest_branch=true custom_composer_file=docker-compose-previous-db.yml config_mode=expert
```

A minimal shell wizard will ask you for all the required variables.

If you want to avoid it, create a file called **.env** at the root of the workspace with these values:

```
EVENTHOS_API_BASE_URL=http://your.ip:2109
EVENTHOS_API_PORT=2109
EVENTHOS_WEB_PORT=2110
JWT_SECRET=******
CRYPTO_KEY=******
MYSQL_PASSWORD=******
SMTP_DEFAULT_RECIPIENT=aa
SMTP_HOST=aa
SMTP_PASSWORD=aa
SMTP_PORT=aa
SMTP_USER=aa
```

If not, just follow the wizard and enter the correct values