## Ubuntu
### PPA
#### 1. Download and add the repository key: 

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 379CE192D401AB61`

#### 2. Add the repository: 

|For this version:| Use this command:  |
| ------------- | ------------- |
| Ubuntu 18.04<br>Linux Mint 19.x   | <code>echo "deb https://dl.bintray.com/scratux/stable bionic main" &#124; sudo tee -a /etc/apt/sources.list</code> |
| Ubuntu 16.04<br>Linux Mint 18.x   | <code>echo "deb https://dl.bintray.com/scratux/stable xenial main" &#124; sudo tee -a /etc/apt/sources.list</code>  |

#### 3. Update packages:
 
`sudo apt-get update`

#### 4. Then install:

`sudo apt-get install scratux`

### Alternative
**Having problems?** Alternatively, you can download directly the `.deb` package from [here](https://github.com/scratux/scratux/releases/download/v1.2/scratux_1.2.0_amd64.deb).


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
