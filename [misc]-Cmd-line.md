## Misc commands
 
### How to make a dir and navigate into it ?
`mkdir movie-bot && cd movie-bot`  

### How to create a file ?
`touch` 

### How to open a folder ? 
`open .`

## SSH and permissions 

### What is an SSH key?   
The Secure Shell (SSH) system can be configured to allow the use of different types of authentication: usually with a password, but you can also authenticate using Public-key Cryptography (as opposed to symmetric cryptography).   
You do this by generating a **SSH key pair**, consisting of: 
* a public key - that will be used for **encryption**, and that you copy to the system you're connecting to ; 
* a private key - that will be used for **decryption**, and that you keep the private key on your own system, or on the system you're connecting from.   

These keys are only used for authentication purposes, and play no role once the connection is established. 
 
![](https://user-images.githubusercontent.com/9762897/44193794-50c10b00-a134-11e8-9d1a-bff1b23c7576.png) 


### How to create an SSH key pair? 
First backup existing keys:  
`mkdir key_backup`
`cp id_rsa* key_backup`  
Then create mine:
`ssh-keygen -t rsa -C "your_email@example.com"` 

### How to add an SSH key?  
`ssh-ad id_rsa* key_backup`  


### How to see permissions?  
`ls -l` 
--> 
`-rw-r--r--@ 1 d068996  1694527156    84 Aug  7 10:52 config` // rw: owner has read and write, r: group has read, everybody has read.  
NB: an "x" would stand for "execute".

### How to change permissions?   
`chmod 600 id_rsa.pub`  

6, 0 and 0 each individually represent the permissions for the user, group, and others, in that order.  
And 6 = 4 + 2. 

4 = "read",
2 = "write",
1 = "execute", 
0 = "no permission". 

`chmod 600 file` – owner can read and write  
`chmod 700 file` – owner can read, write and execute  
`chmod 666 file` – all can read and write  

