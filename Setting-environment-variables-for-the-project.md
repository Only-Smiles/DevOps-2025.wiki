> Last updated: 01.03.2025

Right now our Droplet has been built and deployed using `vagrant up`. Our droplet should never have to be destroyed and built again during the course, but it might happen that we will have to do so, for some reasons unknown at this point in time.

In order to be able to build the Vagrantfile, the developer **must set the following environment variables.**

1. `SSH_KEY_NAME`
2. `DIGITAL_OCEAN_TOKEN`
3. `PRIVATE_KEY_PATH`

This section serves to provide a guide on how to do so.

## SSH_KEY_NAME

This is the name of your own ssh_key, that you should add to our Team DigitalOcean project. Follow the steps below:

1. Navigate to our Digital Ocean Project. 
2. In the left tab, scroll down to Settings
3. Navigate to Security
4. Click Add SSH key
5. Copy your **public ssh key** and give it a key name. 


The name of the key, is the environment variable that you need to set. For example, for Rakul, the name is `rakul_ssh_key`:

<img width="1153" alt="Screenshot 2025-03-01 at 13 46 08" src="https://github.com/user-attachments/assets/d761ac15-2088-4913-a6e5-66c9e95eae4d" />

Now set the environment variable in your system. (I only know how to do it for Mac, otherwise maybe google a bit (sry Daniel). 

Navigate to the `~/.zrch` file and add the following to the file, replacing `<NAME_OF_YOUR_SSH_KEY>`with the name you chose for the key.
 
```vim
export SSH_KEY_NAME="<NAME_OF_YOUR_SSH_KEY>"
```

Save the changes and exit.

## DIGITAL_OCEAN_TOKEN

You need to create a Digital Ocean Token to our Team DigitalOcean project and store it on your laptop.

1. Navigate to our Digital Ocean Project. 
2. In the left tab, scroll down to API
3. Under Tokens > Personal Access Tokens, click Generate New Token
4. Give the token a name, for example `rakul_do_token`
5. Make sure to set the Scopes to Full Access
6. Scroll down and click Generate Token
7. Copy the token

This will generate a long token, something like `dop_v1_291337a3.....`. Make sure to copy the token to the clipboard.

You should now see something like this on the Digital Ocean page:

<img width="1181" alt="Screenshot 2025-03-01 at 14 00 39" src="https://github.com/user-attachments/assets/035577d6-d4e1-4ee3-a403-5c9bb87bf393" />

Now, as before, we have to set the environment variable in the system. Navigate to the `~/.zrch` file and add the following to the file, replacing `<COPY_OF_YOUR_DIGITAL_OCEAN_TOKEN>` with the token that you copied just before.
 
```vim
export DIGITAL_OCEAN_TOKEN="<COPY_OF_YOUR_DIGITAL_OCEAN_TOKEN>"
```

Save the changes and exit.

## PRIVATE_KEY_PATH

Finally we need to set the path to our `private_key`. This should be located somewhere under `~/.ssh`. You might have multiple keys, so **make sure** that you choose the path to the private key, which 'belongs' to the public key that you previously added in our Team DigitalOcean project. I.e. if you added `personal-user.pub` to the project before, you need to use the `personal-user` public key.

Again, set the environment variable by navigating to the `~/.zrch` file and add the following to the file, replacing `<PATH_TO_YOUR_PRIVATE_KEY>` with the actual path to your private key.

```vim
export PRIVATE_KEY_PATH='<PATH_TO_YOUR_PRIVATE_KEY>
```

For example, for Rakul it looks like this:

```vim
export PRIVATE_KEY_PATH='~/.ssh/personal-user'
```

## Verifying that it works

To save and sync the changes that you just made, run `source ~/.zshrc` in your terminal. Now you should be able to verify that it works by running the following three commands from your terminal. Each of them should output the value that you set in your `.zrch` file

```bash
echo $PRIVATE_KEY_PATH
echo $DIGITAL_OCEAN_TOKEN
echo $SSH_KEY_NAME
```