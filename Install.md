
***
# How to install and execute the epiphani execution engine (e3)
Create Playbooks with low code. Combine with local scripts. Share with your team on collaboration tools like slack. 

![overview](https://s3-us-west-2.amazonaws.com/epiphani.ai/e3_overview_diagram.png)


[Video](https://youtu.be/49gi-J4xEvo)

More Videos and Help @ https://epiphani.ai 

You can use this to easily create low code playbooks with local connectors. The connectors can run locally in conjunction with others in the cloud. Your connectors are secure and private only to you. No one else can see them unless you choose to share them. 

## What will you need:
1. A place where you can run python commands
2. An account on https://alpha.epiphani.ai - (please sign up, google signup doesn't work with e3 right now)
3. Slack (optional)

## Install the ecube
On your shell where you can run python do these:

1. Create a virtual environment 

` 
virtualenv e3 
`

2. Source into the virtual environment

`
source e3/bin/activate` 

3. Install ecube

`
pip install epiphani-ecube`

4. Setup config edit ~/.e3.ini and put the following:

```
[DEFAULT]
username = <epiphani username>
password = <epiphani password>
local_install = true <OPTIONAL | Use local installation | Default: false>
local_install_host = localhost <OPTIONAL | IP/FQDN of local installation | Default: localhost>
local_install_port = 31050 <OPTIONAL | GraphQL server port number | Default: 31050>

If you set local_install_host or local_install_port, local_install is automatically set to true
```

5. Create & Run a connector for this endpoint. 

```
e3 runcli --name pawanLaptop
```

## Now you can login to https://alpha.epiphani.ai and create your playbook.

Follow this video:
[Install & Run e3 with epiphani playbooks](https://youtu.be/49gi-J4xEvo)
