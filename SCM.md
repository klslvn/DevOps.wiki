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
Server - central repository of information, distributes components to managed nodes / client / machine<br>
ChefDK - upload code to the server<br>
chef-client - executes instruction in recipes, runs on each node and communicate with the server<br>
Resources - fundamental building blocks / system components, statement of configuration policy, describes the element of infrastructure and the steps needed to bring that item to the desired state<br>
Recipe - group of resources
## Resource - Action
package - install (default)<br>
file - create (default)
## Syntax
package ‘PACKAGE’ - to install the package

resource_type ‘resource_name’ do<br>
property value<br>
end
## Trivia
chef0 - lightweight chef server running in memory<br>
Ohai - System discovery tool - Collects information about managed nodes<br>
Embedded ruby - to create templates<br>
|Property|Ansible|Chef|
|:---|:---|:---|
|Language|Python|Ruby|
# Trivia
Configuration management - process of maintaining consistency over a product’s lifetime<br>
Orchestration - Automation of configuration management<br>
Idempotency - we don’t have to re-apply the changes if it’s already applied