# Project setup 

### Setup OS
   1. Install *[Mint](http://www.linuxmint.com/download.php)* or *[Ubuntu](http://www.ubuntu.com/download)*
   2. Update system and install software-properties-common

   ```sudo apt-get update && sudo apt-get install software-properties-common```

   3. Once the package is installed add the Ansible PPA

   ``` sudo apt-add-repository ppa:ansible/ansible ```

   4. Update the system again and install *Ansible*

   ``` sudo apt-get update && sudo apt-get install ansible ```

   5. Install git

   ``` sudo apt-get install git ```
 
### Repo setup
 1. Create a folder for our repo

    ``` mkdir ~/src ```

 2. Clone the repo to the the folder we just created

    ``` cd ~/src ```

    ``` git clone --recurse-submoules https://github.com/sil-student-projects/web-scriptureforge.git ```

 3. Install the project

    ```cd ~/src/web-scriptureforge/deploy ```

    ```ansible-playbook -i hosts playbook_mint.yml --limit localhost -K ```

 > To see a complete setup guide go the [README_DEVELOPERS](README_DEVELOPERS.md)

### Test it out 
 - Open up your favorite browser and go to [scriptureforge.local](scriptureforge.local)
 - Use the username: admin and password: password to login

### Install rapuma 
> Soon rapuma will be installed with the projects ansible installer but for now it is needs to be done manually

 - Install the SIL [repo](http://packages.sil.org/sil-repository.deb) 
 - Install the dependencies 
   1. update the system
   
      ``` sudo apt-get udpate && sudo apt-get upgrade```

   2. Install some basic packages

      ```sudo apt-get install python-configobj python-argparse python-pypdf pdftk librsvg2-bin ```

   3. Install mercurial

      ``` sudo apt-get install mercurial ```

   4. Clone the palaso packages

      ```hg clone http://hg.palaso.org/palaso-python ~/Projects/palaso-python```

   5. Install the palaso packages

      ``` cd ~/Projects/palaso-python```
      ```./setup.py --nokmn build```
      ``` sudo ./setup.py --nokmn install ``` 

   6. The follow is required for advanced CLI operation

      ```sudo apt-get install evince meld libfont-ttf-scripts-perl libteckit-perl teckit ```


 - Clone the rapuma repo
    1. Make a place for it
       
       ``` mkdir ~/Projects```

    2. Navigate to the Projects folder

       ``` cd ~/Projects```

    3. Clone the repo

       ```git clone https://github.com/sillsdev/rapuma.git```

    4. Change to Dennis' personal branch

       ``` git checkout origin/personal/dennis ```

    5. Build the project

       `./setup.py build`

    6. Install the project 

       `sudo ./setup.py install`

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
 > In this part we will walk through loading comments from the client side through the api.

Let start in typeset.html

[[https://github.com/sil-student-projects/web-scriptureforge/blob/master-sbu/docs/wiki/step%201.png|alt=typeset.html]]

Note the angular setup. We going to use the comment model from our code behind
Now let's go to typeset.js and we see the code behind where we are getting the data 

[[https://github.com/sil-student-projects/web-scriptureforge/blob/master-sbu/docs/wiki/step%202.png|alt=typeset.js]]

Note that getRenderedPageDTO() is called when the page is loaded. Also, that method is where the $scope.Comment is set
Notice the method is calling a "renderedPageService". That object is referenced at the top of the page in the module and controller.


[[https://github.com/sil-student-projects/web-scriptureforge/blob/master-sbu/docs/wiki/step%203.png|alt=typeset.js]]

Navigate to ../typesetting/js.
Here is the renderedPageService.js that we just called in our typeset.js file

[[https://github.com/sil-student-projects/web-scriptureforge/blob/master-sbu/docs/wiki/step%204.png|alt=service]]

Here we see the method called we wanted "getRenderedPageDTO"
This is where the json call is setup to be sent to the server.


Navigate to /Api/Model/Shared/Dto/RightsHelper.php

[[https://github.com/sil-student-projects/web-scriptureforge/blob/master-sbu/docs/wiki/step%205.png|alt=RightsHelper]]

Before we do anything we make sure that the user calling the service has rights to do so.
Once everything is ok. The call is passed to /Api/Service/Sf.php

[[https://github.com/sil-student-projects/web-scriptureforge/blob/master-sbu/docs/wiki/step%206.png|alt=sf.php]]

This is where we pass our call off to the right API in our app.
For this call our API is located at /Api/Model/ScriptureForge/Typesetting/Commands/TypesettingRenderedPageCommands.php

[[https://github.com/sil-student-projects/web-scriptureforge/blob/master-sbu/docs/wiki/step%207.png|alt=dto]]

Here is where the DTO is setup for the client

Finally, this is comments we have been looking for.

[[https://github.com/sil-student-projects/web-scriptureforge/blob/master-sbu/docs/wiki/step%208.png|alt=get comments]]



--------
