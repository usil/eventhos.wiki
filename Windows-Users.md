Here are the steps if you are a windows noob user!

We are tested with git bash, powershell and cmd without success. The only tool that works was Mobaxterm

## Pre-requisites

- docker
- docker compose
- mobaxterm : https://mobaxterm.mobatek.net/download.html
- notepad ++

## Steps

- Clone this url : https://github.com/usil/eventhos.git  
- Open this folder with mobaxterm
```
dos2unix one_click.sh
```
- Start the docker engine
- Run https://github.com/usil/eventhos#usage-get-last-stable-version-default-secrets
- If no errors, you should have all the artifacts ready to use. Check them with `docker ps`

![image](https://github.com/usil/eventhos/assets/3322836/37781c52-17aa-4269-8b51-cc8ec86341f9)

- Get the admin credentials https://github.com/usil/eventhos#admin-credentials
- Go to login https://github.com/usil/eventhos#home-page