By default, we can only use the docker commands with root privileges. Ubuntu requires the use of the sudo prefix. 
For example, if you try to run a hello-world container, the output displays permission was denied.


![image](https://user-images.githubusercontent.com/38832341/192003881-a7c03a92-3c3d-471f-93b8-f717bc01e9b9.png)


To bypass typing sudo every time. Adding the user to the docker group grants privileges equivalent to root.


1. Create the docker group with command.

`sudo groupadd docker`

2. Now, type the following command (making sure to replace [user] with your username):

`sudo usermod -aG docker [user]`

3. Enable the new settings with:

`su - [user]`


4. Lastly, check to confirm the user is now a part of the docker group by running:

`id -nG`

5. To apply these changes, need to reload the shell in order to make the changes take effect. Often need to reboot shell.

`sudo reboot`

Now, setup is done to run docker commands without doing sudo everytime, i.e user is now added to the docker group.

Let's test the docker command without sudo.


![image](https://user-images.githubusercontent.com/38832341/192005709-28739c76-3ee5-4351-bd0d-db92fa3b67ef.png)
