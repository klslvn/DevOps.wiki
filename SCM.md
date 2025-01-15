# Ansible
Ansible tower provides Reporting, web console for management<br>
Playbook - text file containing YAML formatted commands.

## Module and arguments
copy - src, dest<br>
apt / yum - name, state (present, latest, absent)<br>
user - name, state (absent)<br>
service - name, state (restarted)<br>
setup - filter
debug - var

## Trivia
{{ VARIABLE }} to refer a variable<br>
register is used to store the result of a task<br>
hosts, vars, tasks, handlers are root elements<br>
notify calls the handler<br>
If an .yaml file couldn’t be processed, it generates a .retry file
# Chef
## Components
Server distributes components to managed nodes / client / machine<br>
ChefDK - upload code to the server<br>
Client runs on each node and communicate with the server
## Trivia
chef0 - lightweight chef server running in memory<br>
|Property|Ansible|
|:---|:---|
|Language|Python|
# Trivia
Configuration management - process of maintaining consistency over a product’s lifetime<br>
Orchestration - Automation of configuration management