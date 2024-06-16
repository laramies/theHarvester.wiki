## Option 1 - Kali

The easiest way to use theHarvester is by simply using Kali Linux.
<br>
**Make sure you are you using a recent version.**
<br>
From there simply type: ```theHarvester -h``` and you are good to go! 

## Option 2 - Virtualenv 

To use theHarvester with a virtualenv you do the following;

* sudo apt install python3-virtualenv
* virtualenv -p /usr/bin/python3 path/to/create/theHarvester-venv
* source path/to/theHarvester-venv/bin/activate

After doing the above you can be in theHarvester git clone and do the following
```pip3 install -r requirements.txt``` or if you are contributing to theHarvester then you will want to install ```requirements/dev.txt```

## Option 3 - Docker

theHarvester can also be run with Docker.
<br>
First, let's store a local copy of `api-keys.yaml` and build the docker image. 
<br>
```
    $ ~ > git clone https://github.com/laramies/theHarvester 
    $ ~ > cd theHarvester
    $ ~ > mkdir ~/.theHarvester
    $ ~ > cp api-keys.yaml ~/.theHarvester
    $ ~ > docker build -t theharvester .
```

**To launch web server**
<br>
```
    $ ~ > docker run --rm -p 8080:80 --mount type=bind,source="$HOME/.theHarvester/api-keys.yaml",target="/app/api-keys.yaml" theharvester
```

**To launch cli**
``` 
    $ ~ > docker run --rm -it --mount type=bind,source="$HOME/.theHarvester/api-keys.yaml",target="/app/api-keys.yaml" --entrypoint "/root/.local/bin/theHarvester" theharvester -h
```

## Option 4 - From Source

The third option is building from source, simply run these commands
and you are all set! 
<br>
**Make sure you are using Python3.10+ and have pip>=20.3**

``` 
    $ ~ > git clone https://github.com/laramies/theHarvester 
    $ ~ > cd theHarvester

    If developing do:
        $ ~ > python3 -m pip install -r requirements/dev.txt
    Else:
        $ ~ > python3 -m pip install -r requirements/base.txt

    $ ~ > python3 theHarvester.py -h  
```


## API Keys

If you wish to use api keys make sure to edit **api-keys.yaml**

Path to config :
* On OSX : ```/usr/local/etc/theharvester/```

### Modules that require API keys

The api-keys.yml file if installed using the setup.py or in kali are under /etc/theHarvester else it is in the root directory if you have git cloned.

* bevigil - Free upto 50 queries. Pricing can be found here: https://bevigil.com/pricing/osint
* binaryedge - $10/month
* bing
* bufferoverun - uses the free api
* censys - API keys are required and can be retrieved from your [Censys account](https://search.censys.io/account/api).
* criminalip
* fullhunt
* github
* hunter - limited to 10 on the free plan, so you will need to do -l 10 switch
* hunterhow
* netlas - $
* intelx
* pentesttools - $
* projecdiscovery - invite only for now
* rocketreach - $
* securityTrails
* shodan - $
* zoomeye