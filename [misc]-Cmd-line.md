### How to make a dir and navigate into it ?
`mkdir movie-bot && cd movie-bot` 

## SSH and permissions 

### How to create an SSH key? 
First backup existing keys:  
`mkdir key_backup`
`cp id_rsa* key_backup`  
Then create mine:
`ssh-keygen -t rsa -C "your_email@example.com"` 

### How to add an SSH key?  
`ssh-ad id_rsa* key_backup`  

### What is an SSH key? 

### How to see permissions?  
`ls -l` 
--> 
`-rw-r--r--@ 1 d068996  1694527156    84 Aug  7 10:52 config` // rw: owner has read and write, r: group has read, everybody has read.  
NB: an "x" would stand for "execute".

### How to change permissions?  

chmod 0600 id_rsa.pub
chmod 0644 id_rsa.pub

