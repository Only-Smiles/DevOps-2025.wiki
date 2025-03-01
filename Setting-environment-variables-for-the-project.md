
Right now our Droplet has been built and deployed using `vagrant up`. Our droplet should never have to be destroyed and built again during the course, but it might happen that we will have to do so, for some reasons unknown at this point in time.

In order to be able to build the Vagrantfile, the developer **must set the following environment variables.**

`SSH_KEY_NAME`
`DIGITAL_OCEAN_TOKEN`
`PRIVATE_KEY_PATH`

This section serves to explain how to do so.

`SSH_KEY_NAME`: This is the name of your own ssh_key, that you should add to our Team DigitalOcean project.

1. Navigate to our Digital Ocean Project. 
2. In the left tab, scroll down to Settings
3. Navigate to Security
4. Click Add SSH key
5. Copy your **public ssh key** and give it a key name. This key name is the environment variable that you need to set.

For example, for Rakul, the name is rakul_ssh_key:

<img width="1153" alt="Screenshot 2025-03-01 at 13 46 08" src="https://github.com/user-attachments/assets/d761ac15-2088-4913-a6e5-66c9e95eae4d" />

Depending on your operating system, navigate to the `~/.zrch` file and add 
`export SSH_KEY_NAME="rakul_ssh_key"`