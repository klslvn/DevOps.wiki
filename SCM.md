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
Resources - fundamental building blocks / system components / unit of configuration, statement of configuration policy, describes the element of infrastructure and the steps needed to bring that item to the desired state<br>
Recipe - ordered collection of resources<br>
runlist / cookbook - List of recipes, fundamental unit of distribution<br>
&emsp;Berksfile - manage dependencies<br>
&emsp;chefignore - contains files that should be ignored while uploading cookbooks to the chef server<br>
&emsp;spec - directory used for unit testing<br>
&emsp;test - directory used for integration testing<br>
&emsp;metadata.rb - contains version, maintainer<br>
&emsp;README.md<br>
&emsp;recipes - directory contains all recipes
## Files / Directories
cookbooks
recipes/default.rb
## Resource - Action
package - install (default)<br>
file - create (default)
## Syntax
package ‘PACKAGE’ - to install the package<br>
include_recipe 'COOKBOOK::RECIPE' - to refer another recipe<br>
node['ATTRIBUTE'] - to refer to a node attribute<br>

resource_type ‘resource_name’ do<br>
property value<br>
end
## Trivia
chef0 - lightweight chef server running in memory<br>
Ohai - System discovery tool - Collects information about managed nodes<br>
&emsp;Information collected by ohai is put into a node object<br>
&emsp;Values within node objects are called node/system attributes<br>
&emsp;Node objects are rebuilt for every chef-client run<br>
Embedded ruby - to create templates<br>
Action on resources will be taken only if the resources are out of policy<br>
cookbooks contain recipes and static configuration files<br>
Rspec is the unit testing framework<br>
Test Kitchen is the integration testing framework<br>
Items in the runlist are not separated by spaces<br>
|Property|Ansible|Chef|
|:---|:---|:---|
|Language|Python|Ruby|
# Trivia
Configuration management - process of maintaining consistency over a product’s lifetime<br>
Orchestration - Automation of configuration management<br>
Idempotency - we don’t have to re-apply the changes if it’s already applied