# **DISCLAIMER**
Please be aware that Redscan is provided for cyber-security intelligence, and vulnerabilities assertion. It has been created for specific need with adequate legal authorizations. As this tool make active scan, you **MUST HAVE**  an authorization. 

Use it at your own responsibility we cannot be taken responsible for the usage you are doing with this tool. More information in the LICENCE.md

# **QUICK START**

Integrate Github Package.
As Redscan project used Github Package registry, you need to login to github with docker in order to be able to pull the images.
```
docker login https://docker.pkg.github.com
```

Grab the Redscan repository and run the python application red.py:

```bash
git clone github.com/certmichelin/Redscan.git

cd Redscan/

#Not secure. Only use this for demo
python red.py --install-dockprom
python red.py --setup-demo
python red.py --run
```

Connect to https://localhost/

Demo credentials are `demo:demo`.

Go to Magellan to add a masterdomain to your scope or a brand.