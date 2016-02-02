
# Welcome to the SBU web-scriptureforge wiki!
The content below will walk you through getting started with our project
******
# Project setup 

### Setup OS
  Install *[Mint](http://www.linuxmint.com/download.php)* or *[Ubuntu](http://www.ubuntu.com/download)*
  Update system and install software-properties-common

```sudo apt-get update && sudo apt-get install software-properties-common```
 Once the package is installed add the Ansible PPA

 ``` sudo apt-add-repository ppa:ansible/ansible ```

  Update the system again and install *Ansible*
 ``` sudo apt-get update && sudo apt-get install ansible ```

  Install *git*

 ``` sudo apt-get install git ```
 
### Repo setup
 Create a folder for our repo

``` mkdir ~/src ```

  Clone the repo to the the folder we just created


``` cd ~/src ```
``` git clone --recurse-submoules https://github.com/sil-student-projects/web-scriptureforge.git ```

   Install the project

```cd ~/src/web-scriptureforge/deploy ```

```ansible-playbook -i hosts playbook_mint.yml --limit localhost -K ```

> To see a complete setup guide go the [README_DEVELOPERS](README_DEVELOPERS.md)

### Test it out 
 - Open up your favorite browser and go to [scriptureforge.local](scriptureforge.local)
 - Use the username: admin and password: password to login

### Install rapuma 
> Soon rapuma will be installed with the projects ansible installer but for now it is needs to be done manually

 1.  Install the SIL [repo](http://packages.sil.org/sil-repository.deb) 
 2.  Install the dependencies 
  update the system

  ``` sudo apt-get udpate && sudo apt-get upgrade```

 Install some basic packages

  ```sudo apt-get install python-configobj python-argparse python-pypdf pdftk librsvg2-bin ```

  Install mercurial

  ``` sudo apt-get install mercurial ```

  Clone the palaso packages

  ```hg clone http://hg.palaso.org/palaso-python ~/Projects/palaso-python```

   Install the palaso packages

  ``` cd ~/Projects/palaso-python```
  ```./setup.py --nokmn build```
  ``` sudo ./setup.py --nokmn install ``` 

  The follow is required for advanced CLI operation
  ```sudo apt-get install evince meld libfont-ttf-scripts-perl libteckit-perl teckit ```


 3. Clone the rapuma repo
	Make a place for it

	``` mkdir ~/Projects```

	Navigate to the Projects folder

	``` cd ~/Projects```

	Clone the repo

	```git clone https://github.com/sillsdev/rapuma.git```

        Change to Dennis' personal branch

	``` git checkout origin/personal/dennis ```

	Build the project

	`./setup.py build`

	Install the project `sudo ./setup.py install`

---------
# IDE

- Install your favorite IDE
 > For this guide we are going to use phpStorm

- Download [phpStorm](https://www.jetbrains.com/phpstorm/download/download-thanks.html?platform=linux)
 > Students can get jetbrains products for free. See [here](https://www.jetbrains.com/student/) for more information.

 #### Javascript debugger

 #### Php debugger

--------
# Development
--------
