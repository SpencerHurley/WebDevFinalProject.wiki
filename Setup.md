Make a directory to work in.
To retrieve front-end code:
git clone https://github.com/SpencerHurley/WebDevFinalProject.git

To retrieve back-end code: 
https://github.com/SpencerHurley/WebDevBackEnd.git

To import data from my hosted database on heroku:
mongodump -h ds117691.mlab.com:17691 -d heroku_wq6rt60n -u localuser -p testtest1 -o /data/dir

In /node-server (which should be created after cloning git repo):
   in ./server.js:
      change app.listen(process.env.PORT || 4000) to app.listen(4000) on line 33
      change "https://runningappwebdev2018.herokuapp.com"  to "http://localhost:4200" on line 18 to allow access 
      from local host.

In /angular-running:
   for each service in /services:
       change each fetch url's prefix from 'https://sheltered-fjord-29617.herokuapp.com' to 
       'http://localhost:4000'
   in ./server.js:
       change app.listen(process.env.PORT || 8080) to app.listen(8080)


