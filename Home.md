# Welcome to the aws-bootstrap wiki!

## Creating our application

We will need git and npm installed. But don’t worry, these are already installed on our platform. So you can straight away use them in our terminal widget.

Now, let’s create our bare-bones application, along with a git repository to store it.

```bash
mkdir aws-bootstrap && cd aws-bootstrap
git init
npm init -y
```
Our application is going to listen for HTTP requests on port 8080 and respond with “Hello World”. The entire application will be in one file, server.js.

``server.js``
```javascript
const { hostname } = require('os');
const http = require('http');
const message = 'Hello World\n'; 
const port = 8080; # we’ll run the server on port 8080 because port numbers below 1024 require root privileges.
const server = http.createServer((req, res) => { 
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end(message);
});
  server.listen(port, hostname, () => {
    console.log(`Server running at http://${hostname()}:${port}/`);
});
```

We can run our application directly with the node command.

```bash
node server.js
Server running at http://localhost:8080/
```
And we can test it with curl from another terminal window.

```bash
curl localhost:8080
# Output: Hello World
```
Next, let’s use a process manager to monitor our application so that it automatically restarts if it crashes. To do this, we need to modify our package.json file.

```json
{
  "name": "aws-bootstrap",
      "version": "1.0.0",
      "description": "",
      "main": "server.js",
      "scripts": {
  "start": "node ./node_modules/pm2/bin/pm2 start ./server.js --name hello_aws --log ../logs/app.log ", # From now on, we’ll use npm start to start our application via pm2.pm2 will monitor it under the name hello_aws and send its stdout to ../logs/app.log # We’ll use npm stop to tell pm2 to stop our application.
  "stop": "node ./node_modules/pm2/bin/pm2 stop hello_aws", # A dummy build step. Your actual production build process goes here.
  "build": "echo 'Building...'"  },
  "dependencies": { 
    "pm2": "^4.2.0"  # Takes a dependency on pm2, a node process manager.
  } 
}
```
Now, we need to use npm to get the new dependency we added in package.json.

```bash
npm install
```

In package.json we specified that the application’s logs are sent to ../logs. Having the directory for logs outside the application’s directory will be important when we deploy this with CodeDeploy, since it prevents the logs directory from being deleted with every deployment. For now, let’s create the directory manually on our local machine.

```bash
mkdir ../logs
npm start
# Output:
# [PM2] Applying action restartProcessId on app [hello_aws](ids: [ 0 ])
# [PM2] [hello_aws](0) ✓
#[PM2] Process successfully started
┌────┬────────────┬───────┬──────┬───────────┬──────────┬──────────┐
│ id │ name       │ mode  │ ↺    │ status    │ cpu      │ memory   │
├────┼────────────┼───────┼──────┼───────────┼──────────┼──────────┤
│ 0  │ hello_aws  │ fork  │ 0    │ online    │ 0%       │ 8.7mb    │

curl localhost:8080
#Output: Hello World

# And with everything working, we can now commit all our changes to git.
git add server.js package.json package-lock.json
git commit -m "Create basic hello world web application"
```

---

# Pushing our code to GitHub

If you don’t already have a GitHub account, [create one](https://github.com/) (it’s free for simple projects like this).

Next, create a [new GitHub repository](https://github.com/new). We named ours aws-bootstrap. The repository needs to be public for now, but we’ll be able to make it private once we set up CodeBuild.

Now that we have a GitHub repository, let’s push our local changes to GitHub.

```bash
git remote add origin https://github.com/<username>/aws-boostrap.git  #  replace <username> with your GitHub username.
git push -u origin master
```