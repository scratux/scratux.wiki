## Ubuntu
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