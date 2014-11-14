To use SuperDevMode together with PhoneGap following setup needs to be done:


1. Copy following JavaScript file into your www folder: 

        gwt-phonegap-sdm.js

You can download the file from [here](https://raw.githubusercontent.com/mgwt/gwtphonegap/master/src/main/java/com/googlecode/gwtphonegap/client/sdm/gwt-phonegap-sdm.js).

This file will load your application from the SuperDevMode server.

2. Don`t load your application in your index.html anymore. Remove 

        <script type="text/javascript" language="javascript" src="<module_name>/<module_name>.nocache.js"></script>

3. Instead we want to load the application from the SuperDevMode server. Add following lines to the head of your index.html file:

         <meta name="sdm_host" value="<youripaddress>">
         <meta name="sdm_port" value="9876">
         <meta name="sdm_module" value="<module_name>">
         <script type="text/javascript" src="gwt-phonegap-sdm.js"></script>

* &lt;youripaddress&gt;: IP address of your computer
* &lt;module_name&gt;: Your GWT module name

If you have done this you can simply reload the application by putting a button into your application and calling: 

        Window.Location.reload();

With this setup you just need to press the refresh button and your application gets recompiled.

Another method is to use Phonegap's developer app, as described on: http://app.phonegap.com/ . With this method, changing any file in phonegap's www/index.html would trigger a reload on your phone, which will in turn trigger an SDM recompile.