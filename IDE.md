####Install
- Install your favorite IDE
 > For this guide we are going to use phpStorm as our IDE and Chrome as the browser

- Download [phpStorm](https://www.jetbrains.com/phpstorm/download/download-thanks.html?platform=linux)
 > Students can get jetbrains products for free. See [here](https://www.jetbrains.com/student/) for more information.

#### Javascript debugger
- Install [JetBrains Chrome extension](https://chrome.google.com/webstore/detail/jetbrains-ide-support/hmhgeddbohgjknpmjagkdomcpobmllji)
- Launch phpStorm and go to Run > Edit Configuration.
- Click the "+" and select Java script debugging
- Name the configuration whatever you would like
- Set the URL to http://scriptureforge.local
- Set the Browser to Chrome.
- Apply and click OK

You should be able to debug now by clicking on the green bug icon at the top right hand corner of phpStorm.

>For more information go to [here](https://www.jetbrains.com/phpstorm/help/configuring-javascript-debugger.html)

#### Php debugger
1. Create a php file called info.php wherever you would like.
     ```nano info.php```
2. Enter this code into the file.
     ```<?php phpinfo(); ?> ```
3. Save this file and exit.
4. Run the file we created with ```php info.php```
5. Go to this [url](https://xdebug.org/wizard.php)
6. Copy and pasted the output from info.php into the text area on xdebug.org - yes all of it.
7. Click analyse my phpinfo() output.
8. Follow the instruction the site gives but you can ignore step 4
9. Make sure your php.ini config for xdebug looks like this
```
[Xdebug]
zend_extension="/usr/lib/php5/20121212/xdebug.so"
xdebug.remote_enable=1
xdebug.remote_port="9000" 
```
10. Install [xdebug helper](https://chrome.google.com/webstore/detail/xdebug-helper/eadndfjplgieldjbigjakmdgkmoaaaoc?utm_source=chrome-app-launcher-info-dialog) for chrome.
11. Navigate to scriptureforge.local and open a typesetting project
12. Set xdebug helper to "debug"
13. Open phpStorm and click start listing for PHP debug connections. It looks like a phone icon and it is by the debug button.
14. Set some breakpoints in the API and click on the action on the page that will call the API.

Php debugging should now be working.

> For more info go [here](https://confluence.jetbrains.com/display/PhpStorm/Debugging+PHP+Web+Applications+with+Run+Debug+Configurations) or use google.
