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


chmod 0600 id_rsa.pub
chmod 0644 id_rsa.pub

