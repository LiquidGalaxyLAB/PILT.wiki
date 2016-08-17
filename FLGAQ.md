Welcome to the Frequently Liquid Galaxy Answer Questions

**My server can not communicate with LG master**

If you try to send KML to LG and nothing happens could happen that they don't trust each other. 

Try using:
`ssh <lg_ip>`
Ensure to answer yes in order to share the ssh key between both machines.

**My server can not comunicate with LG master but I've shared the key.**

Check the liquidgalaxy/lgCommunication.py project in PILT root and find ssh or sshpass connections. You will be able to see the password that we have been using in our LG development systems. You should probably change it in order to work.

**I closed the project but I can't relaunched again, port locked**

Some times python processes still runs in background after the Ctrl+C closing, you can try this trick:

`ps -e | grep python`

`kill -9 <python_pids>`


**When I try to install mkvirtualenv it doesn't work**

First of all be sure to have virtualenv installed, if doesn't:
`sudo apt-get install virtualenv`

Second step, follow the mkvirtualenv [instructions](https://virtualenvwrapper.readthedocs.io/en/latest/) to install it.


