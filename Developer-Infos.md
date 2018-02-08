## E2E Screenshots from Travis
TestCafe generates screenshots on test failures and Travis will upload them [to a HTW server](http://www-stl.htwsaar.de/hinweise/ssh.html) via ssh. You can access them:
- at htw or with vpn: `www1.htwsaar.de/~jasteuer/sqe/screenshots` 
- with a [ssh tunnel](http://www.netzmafia.de/skripten/internet/ssh-tunnel.html) from home: 
    - to setup the tunnel: `ssh -L 9000:www1.htwsaar.de:80 <yourname>@stl-s-stud.htwsaar.de`
    - login with your default htw password 
    - `http://localhost:9000/~jasteuer/sqe/screenshots` 

**Note** 
- all screenshots will be delted at 00:00 (crontab)
- If no screenshots are available the given url response with a 404 error
- this is a temporary solution only