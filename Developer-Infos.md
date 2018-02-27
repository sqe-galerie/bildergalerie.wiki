## Deploy on demo instance
Travis will trigger the deployment of our application on the demo instance at www.demo.hildes-bildergalerie.de.

You can verify if the deployment has worked by checking the date returned by http://demo.hildes-bildergalerie.de/installed_at.txt. Keep in mind that travis will trigger the deployment script only if the current branch is the `develop` branch.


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

## Clear Githubs Image Cache
Github caches images, e.g. the travis build badge and sonar coverage badge. To clear the cache:

    // run this in the browser console while you are on the github page with broken badges
    console.log([...document.querySelectorAll('img')].map(x => 'curl -X PURGE '+x.getAttribute('src')).join("\n"))

    // execute the relevant curl-commands in your terminal 
