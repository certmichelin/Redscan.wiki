Integrate Github Package.
As Redscan project used Github Package registry, you need to login to github with docker in order to be able to pull the images.
```
docker login https://docker.pkg.github.com -u USERNAME -p TOKEN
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

