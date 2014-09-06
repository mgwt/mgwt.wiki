## import the project

Use 'File > Import Project ...' and select the pom.xml in the mgwt.showcase folder. Click 'Next' in the 'Import Project from Maven' Screens and then 'Finish'.
The dependencies for the showcase application will be imported automatically. Note: at this moment the showcase application uses mgwt 2.0.0-beta2. If you want to work with the release candidate you need to replace 
    
    <dependency>
        <groupId>com.googlecode.mgwt</groupId>
        <artifactId>mgwt</artifactId>
        <version>2.0.0-beta2</version>
    </dependency>

with

    <dependency>
        <groupId>com.googlecode.mgwt</groupId>
        <artifactId>mgwt</artifactId>
        <version>2.0.0-rc1</version>
    </dependency>

in the pom.xml

## compile

To compile the application, go to 'Build > Build Artifacts > All Artifacts'. This will take a couple of seconds. The compiler output is in mgwt.showcase/target. This can be confusing because you will not see the directory in intellij (You can change this with Right Click, 'Open Module Settings', select the 'Sources' Tab, select the 'target' directory, and unpress the 'Excluded' button). 

## run

Go to 'Run > Edit Configurations' and add a new GWT configuration. Name it 'showcase' (or whatever) and select Module mgwt-showcase. If you are on OSX and you have installed the GWT Developer Plugin in Chrome you can just run the configuration you just created and point your browser to http://127.0.0.1:8888/index.html?gwt.codesvr=127.0.0.1:9997 

If you are running linux you might encounter a bit of a problem right now. If you try to run developer mode with chrome you get 'Sorry, the GWT Developer Plugin no longer works with Chrome on Linux'. Also, if you try to go to http://127.0.0.1:8888 you get nothing, because the compiler output lives in 'target'. Of course if you want to just have a look at the compiled code you can open mgwt.showcase/target/mgwt-showcase-2.0.0-SNAPSHOT/index.html in Chrome. 

## run in super dev mode

Ultimately, you will not be able to use dev mode on mobile devices anyways (since there is not GWT Developer Plugin for mobile browsers). 

To set up super dev mode, first go to 'Run > Edit Configurations' and duplicate the 'showcase' configuration you created earlier. Name the duplicate 'showcase super dev mode' and check the 'Use Super Dev Mode' box. 

Now Run the 'showcase super dev mode' configuration and eventually you will see

    The code server is ready.
    Next, visit: http://localhost:9876/

Create the bookmarks as indicated on the page. If you now run the 'showcase' configuration (while 'showcase super devmode' is still running) and go to http://127.0.0.1:8888 you will get a whitepage and an error "GWT module 'showcase' may need to be (re)compiled". Don't panic, click 'ok' and then click the 'Dev Mode On' bookmark you created. Hit 'compile', dismiss the error a second time, and you should see the showcase application (now running in super dev mode). 

### getting rid of the error 
A simple (admittedly no the most elegant) solution is to create a build.xml in mgwt.showcase and fill it with the following:

    <?xml version="1.0" encoding="utf-8" ?>
    <project name="mgwtshowcase" default="copy" basedir=".">
    <target name="copy">
        <mkdir dir="src/main/webapp/showcase"/>
        <copy todir="src/main/webapp/showcase">
            <fileset dir="target/mgwt-showcase-2.0.0-SNAPSHOT/showcase"/>
        </copy>
    </target>
    </project> 

Right click on the build.xml and 'Add as Ant Build File'.
If you do this, you can then go to 'Project Settings', select 'Artifacts', select one of the two artifacts and in the tab 'Post-Processing' check 'Run Ant Target' and select 'copy'. 
This way, every time you build the artifacts, the compiled app will be copied to the 'webapp' folder in src/main. 

You then need to 

* run 'showcase super dev mode' 
* build all artifacts 
* run 'showcase'

if you then go to http://127.0.0.1:8888/index.html you will see the compiled app (and no error). 

## test on mobile devices

### android 

#### emulator
Just fire up an avd and browse to 10.0.2.2:8888 (the ip is the host's localhost in the android emulator). You can simply paste the URL from your desktop browser's 'Dev Mode On' bookmark in the address bar.  
// TODO: showcase doesn't work in emulator?

### device
If you want to test on a device, assuming your pc and your device are in the same wifi, you can point the server to your pc's local ip. In order to do this, Duplicate your run configurations and add 

    -bindAddress 192.168.0.123
    
in the 'Dev Mode Parameters' of the duplicates (substitute your IP). 
Run super dev mode as usual and visit 192.168.0.123:8888 on your device. If you are having trouble creating the super dev mode bookmarks (192.168.0.123:9876) you can keep the URL as text somewhere and paste it in the address bar as needed. 

### ios
visit  http://127.0.0.1:8888 in the simulator

### using cordova
If you have installed cordova http://cordova.apache.org/docs/en/3.5.0/guide_cli_index.md.html#The%20Command-Line%20Interface 
you can

    $ cordova create showcase com.mgwt.showcase ShowCase

copy the contents of  mgwt.showcase/target/mgwt-showcase-2.0.0-SNAPSHOT/ into the showcase/www folder and  

    $ cordova platform add android
    $ cordova run android

to install and run the showcase as a 'native' app (similarly for ios).

