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


`gpasswd -a deploy sudo`


`exit`
`ssh deploy@[ip-address]`
`mkdir .ssh`
`exit`

Create ssh key on local computer:
`ssh-keygen -t rsa`

Push your ssh key to authorized_keys on the remote server:

`scp ~/.ssh/id_rsa.pub deploy@[ip-address]:~/.ssh/authorized_keys`


https://gist.github.com/learncodeacademy/35045e64d2bbe6eb14f9

flightplan.js

    var plan = require('flightplan');

    var appName = 'mentorpower';
    var username = 'deploy';
    var startFile = 'bin/www';

    var tmpDir = appName+'-' + new Date().getTime();

    // configuration
    plan.target('staging', [
       {
         host: '104.131.93.214',
         username: username,
         agent: process.env.SSH_AUTH_SOCK
       }
     ]);

     plan.target('production', [
      {
         host: '104.131.93.215',
         username: username,
         agent: process.env.SSH_AUTH_SOCK
       },
     //add in another server if you have more than one
     // {
     //   host: '104.131.93.216',
     //   username: username,
     //   agent: process.env.SSH_AUTH_SOCK
     // }
     ]);

    // run commands on localhost
    plan.local(function(local) {
      // uncomment these if you need to run a build on your machine first
      // local.log('Run build');
      // local.exec('gulp build');

      local.log('Copy files to remote hosts');
      var filesToCopy = local.exec('git ls-files', {silent: true});
      // rsync files to all the destination's hosts
      local.transfer(filesToCopy, '/tmp/' + tmpDir);
    });

    // run commands on remote hosts (destinations)
    plan.remote(function(remote) {
      remote.log('Move folder to root');
      remote.sudo('cp -R /tmp/' + tmpDir + ' ~', {user: username});
      remote.rm('-rf /tmp/' + tmpDir);

      remote.log('Install dependencies');
      remote.sudo('npm --production --prefix ~/' + tmpDir + ' install ~/' + tmpDir, {user: username});

      remote.log('Reload application');
      remote.sudo('ln -snf ~/' + tmpDir + ' ~/'+appName, {user: username});
      remote.exec('forever stop ~/'+appName+'/'+startFile, {failsafe: true});
      remote.exec('forever start ~/'+appName+'/'+startFile);
     });


Github Repo downloaden
Kies de juiste directory, er wordt in de directory waarin je het git commando geeft, een directory aangemaakt \mentorpower (repo naam).

`git clone https://github.com/benstuijts/mentorpower.git`