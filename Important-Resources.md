https://www.youtube.com/watch?v=oxFr7we3LC8&t=2290s ---> Tutorial Video[from 01:16:23 deployment steps started]

https://app.netlify.com/teams/roysubham505/overview --> Here we have deployed frontend part
                                                        inside the root frontend typr "npm run build" and enter --> Open netlify and just drag and drop 
                                                        the build folder


https://dashboard.heroku.com/apps/subham-videochat/deploy/heroku-git ---> Backend is deployed here with script in Procfile "web: node index.js" and in package.json, under script  "start": "node index.js" and add node_modules to .gitignore file