Make a directory to work in.
To retrieve front-end code:
git clone https://github.com/SpencerHurley/localFrontEnd

To retrieve back-end code: 
git clone https://github.com/SpencerHurley/localBackEnd

To import data from my hosted database on heroku:
mongodump -h ds117691.mlab.com:17691 -d heroku_wq6rt60n -u localuser -p testtest1 -o /data/dir


To run:
in container directory: mongod
in /nodeserver : node server.js
in /running-angular : ng serve


