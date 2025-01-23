# Jenkins
## API
/restart to restart jenkins<br>
/systeminfo to see the environment variable<br>
/cli to see info on using cli jar<br>
/job/JOB/build?token=TOKEN to trigger a job
## Environment Variable
JENKINS_HOME
## File
.jenkins is the default home directory<br>
/var/jenkins_home is home directory in container<br>
JENKINS_HOME/secrets/initialAdminPassword stores the admin password
## Plugin
Provide additional functionality<br>
Ansicolor - to print colored output<br>
Deploy - to deploy in tomcat / jboss<br>
Parameterized Trigger - to send parameters to downstream<br>
Role Strategy - to manage roles
## Navigation
Credentials --> Jenkins --> Global Credentials --> Add Credentials

Manage Jenkins --> Configure System to configure jenkins home directory, root directory, build directory, system message, number of parallel jobs, quiet period, retry count, project naming, environment variables, target hosts<br>
Manage Jenkins --> Configure Global Security to configure system message format, RBAC<br>
Manage Jenkins --> Manage Users<br>
Manage Jenkins --> Manage Plugins<br>
Manage Jenkins --> Manage and Assign Roles<br>
Manage Jenkins --> Manage Nodes to set labels
## Trivia
Quiet period - wait time before triggering a build<br>
Status - Grey (Not run), Red (Failed), Blue (Success)<br>
Weather depends on the last 5 run<br>
Release is a deployment in a production environment<br>
Enabling "This project is parameterized" allow us to enter value for variable, during build.