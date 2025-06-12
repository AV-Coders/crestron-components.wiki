# Setup required
Use the projects section to upload the ch5z to the processor.

To bypass the login page you can add a token to the url after turning off userpageauth and generating a token
```
userpageauth off
websockettoken generate
```
go to https://[contoller ip]/[ch5 project name]/index.html?authToken=[token]&ipid=[IPID]