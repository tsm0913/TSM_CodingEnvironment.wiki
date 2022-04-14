SSH allows you to securely connect to a remote server.

## Setting up on Mac
1. From your base folder, create a .ssh folders
`mkdir -p ~/.ssh`
2. Enter the directory 
`cd ~/.ssh`
3. Create a SSH key file
`ssh-keygen -t rsa`
4. Press enter to accept the default key location, or give a custom location. Type in a passphrase. A private key is saved to id_rsa and is used to verify the public key saved as "id_rsa.pub." NEVER SHARE THE PRIVATE KEY WITH ANYONE.
5. Try to open config file
`open -t config`
If this does not exist, create one and then open it by typing:
`touch config
open -t config`
6. Edit your SSH file to include relevant information, e.g.
> Host tibby<br>
>	HostName 123.456.789.01<br>
> 	Port 12345<br>
> 	User tibby<br>
> 	IdentityFile ~/.ssh/<name_of_your_ssh_key_file><br>