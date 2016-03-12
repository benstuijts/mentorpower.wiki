Node.js upgraden naar de laatste versie:

`sudo npm cache clean -f`
`sudo npm install -g n`
`sudo n stable`

Git installeren

`sudo apt-get install git-all`

Create Deploy User

`sudo useradd --create-home -s /bin/bash deploy`
`sudo adduser deploy sudo`
`sudo passwd deploy`

Update the new.password

`exit`
`ssh deploy@[ip-address]`
`mkdir .ssh`
`exit`

Push your ssh key to authorized_keys on the remote server:

`scp ~/.ssh/id_rsa.pub deploy@[ip-address]:~/.ssh/authorized_keys`


https://gist.github.com/learncodeacademy/35045e64d2bbe6eb14f9




Github Repo downloaden
Kies de juiste directory, er wordt in de directory waarin je het git commando geeft, een directory aangemaakt \mentorpower (repo naam).

`git clone https://github.com/benstuijts/mentorpower.git`
