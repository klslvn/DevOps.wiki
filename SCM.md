# Ansible
## Components
Ansible tower provides Reporting, web console for management<br>
Playbook - text file containing YAML formatted commands<br>
Inventory - contains information about target host
## Environment Variable
ansible_host<br>
ansible_connection<br>
ansible_user<br>
ansible_private_key_file
## Module and arguments
copy - src, dest<br>
apt / yum - name, state (present, latest, absent)<br>
user - name, state (absent)<br>
service - name, state (restarted)<br>
setup - filter<br>
debug - var, msg<br>
ping<br>
template - src, dest
## Syntax
[GROUP] to define a group of server that share the same attributes<br>
[all:vars] to define environment variables
ansible HOST -m MODULE
## Trivia
{{ VARIABLE }} to refer a variable<br>
register is used to store the result of a task<br>
hosts, vars, tasks, handlers are root elements<br>
notify calls the handler<br>
If an .yaml file couldn’t be processed, it generates a .retry file
# Chef
## Components
Server - central repository of information, distributes components to managed nodes / client / machine, search node objects associated with the infrastructure, maintains a searchable index of all nodes<br>
Client - hosts that can communicate with the server<br>
Nodes - hosts that are managed by server<br>
ChefDK - upload code to the server, ruby is embedded<br>
chef-client - executes instruction in recipes, runs on each node, stores node objects in the server, and communicate with the server every 30 minutes<br>
Resources - fundamental building blocks / system components / unit of configuration, statement of configuration policy, describes the element of infrastructure and the steps needed to bring that item to the desired state<br>
Recipe - ordered collection of resources<br>
runlist / cookbook - List of recipes, fundamental unit of distribution<br>
Berkshelf - Dependency manager utility for cookbooks<br>
&emsp;Berksfile - manage dependencies<br>
&emsp;chefignore - contains files that should be ignored while uploading cookbooks to the chef server<br>
&emsp;spec - directory used for unit testing<br>
&emsp;test - directory used for integration testing<br>
&emsp;metadata.rb - contains version, maintainer<br>
&emsp;README.md<br>
&emsp;recipes - directory contains all recipes<br>
Template - embedded ruby to generate static content from a template file, better than file resource<br>
Roles - custom runlist
## Files / Directories
cookbooks<br>
&emsp;COOKBOOK<br>
&emsp;&emsp;files<br>
&emsp;&emsp;&emsp;default<br>
&emsp;&emsp;test/integration/default/default_test.rb - test cases<br>
&emsp;&emsp;spec/unit/recipes/default_spec.rb - test cases<br>
&emsp;&emsp;.kitchen.yml - Test Kitchen configuration file<br>
&emsp;templates<br>
environments<br>
&emsp;ENVIRONMENT.rb - contains cookbook for an environment<br>
recipes<br>
&emsp;default.rb<br>
chef-repo<br>
&emsp;cookbooks<br>
&emsp;roles<br>
&emsp;data_bags<br>
&emsp;README.md<br>
&emsp;.chef/knife.rb - to communicate with chef server<br>
/etc/chef/client.rb - config file for chef-client<br>
/etc/chef/client.pem - to do encryption at node level
## Resource - Action
package - install (default)<br>
file - create (default)
template - dynamic content<br>
cookbook_file - static content<br>
remote_file<br>
bash - code<br>
execute - command (platform independent)<br>
directory - recursive<br>
user<br>
group - members, append<br>
log - message, level<br>
chef_handler
## Syntax
package ‘PACKAGE’ - to install the package<br>
include_recipe 'COOKBOOK::RECIPE' - to refer another recipe<br>
node['ATTRIBUTE'] - to refer to a node attribute<br>
node.default[‘COOKBOOK’][‘RECIPE’] - to override<br>

resource_type ‘resource_name’ do<br>
property value<br>
end<br>

variables(<br>
	:VARIABLE_NAME => ‘VALUE’<br>
)<br>

not_if, only_if - guard properties, to apply recipe on condition<br>

notifies :ACTION, ‘resource_type[NAME]’, :TIMER<br>
subscribes :ACTION, ‘resource_type[NAME]’, :TIMER<br>

depends ‘COOKBOOK’, ‘= VERSION’ - to install the exact version<br>
depends ‘COOKBOOK’, ‘-> VERSION’ - to install any version above<br>
depends ‘COOKBOOK’ - to install the latest version<br>

default_attributes ‘ATTRIBUTE’ => {<br>
‘attribute1’ => ‘value1’,<br>
‘attribute2’ => ‘value2’<br>
}<br>

VARIABLE = search(‘INDEX’,‘KEY: VALUE’) - to store the queried output into a variable<br>
chef_environment:#{node.chef_environment} - to filter the nodes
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
erb - embedded ruby - allows to build the code in native file format, tags start with <% and end with %>, statements are executed and not printed, to print use <%=, use @VARIABLE to refer to value<br>
TIMER<br>
&emsp;:delayed - executes notification after executing actions in current resource<br>
&emsp;:before - executes notification before executing actions in the current resource<br>
&emsp;:immediately - executes notification immediately<br>
Index<br>
&emsp;Node index - indexes all the node objects of the infrastructure<br>
&emsp;Role index - keeps track of all nodes that have the same role<br>
&emsp;Environment index - logical separation of nodes that describes the life cycle of an application, _default, restricts the version of resource<br>
&emsp;Client index - list of machines that are authenticated to talk to the chef server<br>
&emsp;Data bags - custom sets of data kept only within the chef server, shared between nodes<br>

Rubocop - linting tool that scans ruby code for best practices suggested by the ruby community<br>
Foodcritic - linting tool specific to chef<br>
ChefSpec - written in RSpec<br>
Test Kitchen - written in Inspec<br>

Downloading starter kit for an organization resets user key<br>
Unzipping chef-starter.zip extracts chef-repo directory<br>
Bootstrapping - installs chef-client, runs ohai, converges the node and saves node object to chef server<br>
After defining the node attribute that overrides the recipe's default attribute, include the recipe<br>
depends directive should be added in wrapper cookbook's metadata.rb<br>
If the cookbook is frozen during upload, change the version in the metadata.rb file before running berks upload<br>
Node attribute can be set in attributes/default.rb, cookbook's default recipe, role<br>
Node objects can be accessed by all the recipe<br>
# Trivia
Configuration management - process of maintaining consistency over a product’s lifetime<br>
Orchestration - Automation of configuration management<br>
Idempotency - we don’t have to re-apply the changes if it’s already applied<br>
Specify multiple actions for a resource in an array. Else, chef-client will display information only about the last action<br>
|Property|Ansible|Chef|
|:---|:---|:---|
|Language|Python|Ruby|