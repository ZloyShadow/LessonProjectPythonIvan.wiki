1. download and install ansible
2. Configuring SSH access to Ansible hosts
3. configuring hosts in ansible
I will describe these three steps in detail later on. 
4. getting the playbook ready to work open a new file nano playbook.yml 
![Screenshot_12](https://github.com/ZloyShadow/LessonProjectPythonIvan/assets/97873874/a8048c88-9ddf-47b0-b5e0-fcc9d28d82ea)
hosts declares which servers the Ansible management node will target
become specifies whether all commands will be executed with elevated root privileges
vars allows you to store data in variables
![Screenshot_13](https://github.com/ZloyShadow/LessonProjectPythonIvan/assets/97873874/73871f82-34e9-4604-b790-a0cbf63229ff)

container_count: the number of containers to create.
default_container_name: default container name.
default_container_image: the default Docker image to be used when creating containers.
default_container_command: default command to start new containers.


