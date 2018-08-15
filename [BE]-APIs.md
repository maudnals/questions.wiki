### What's an API key? 
(also sometimes called "token") 
It's simply an identifier for an API user.
What's meant with "API key" is usually a **public key**, i.e. not strictly secret. 
It can be used by the API provider to:
- limitate the number requests for a given user (to prevent too high volumes)
- track which users are making which requests. 

Public vs private key: 
When a server receives an API call, it needs to know two things: Who is making the call, and whether or not the call is legitimate.
 