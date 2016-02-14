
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
