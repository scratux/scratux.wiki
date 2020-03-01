## Raspberry Pi (Raspbian)
### PPA
#### 1. Download and add the repository key: 

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 379CE192D401AB61`

#### 2. Add the repository: 

`echo "deb https://dl.bintray.com/scratux/stable buster main" | sudo tee -a /etc/apt/sources.list`

#### 3. Update packages:
 
`sudo apt-get update`

#### 4. Then install:

`sudo apt-get install scratux`

### Alternative
**Having problems?** Alternatively, you can download directly the `.deb` package from [here](https://github.com/scratux/scratux/releases/download/v1.3/scratux_1.3.0_armv7l.deb).