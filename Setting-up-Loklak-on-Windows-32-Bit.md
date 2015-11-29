### A quick way to have a loklak server.
Copy a fresh run install of a Loklak build from Linux box and copy some Java files.

Temporary source only. (183-193 Mb download)
7z [Here](http://loklak.mnsnet.ca/loklak_server.7z)
Rar [Here](http://loklak.mnsnet.ca/loklak_server.rar)
Self extracting [Here](http://loklak.mnsnet.ca/loklak_server.exe)

Remove all Java from PC using Add Remove Programs. 
Download 32 Bit java from [here](http://download.cnet.com/Java-Development-Kit-32-bit/3000-2218_4-12091.html)

Install Cnet.com download of java. I had to Ignore the OS out of date messages. 
I Modified, As per solution for the java error. [here](http://stackoverflow.com/questions/18123144/missing-server-jvm-java-jre7-bin-server-jvm-dll)

1. After that go to `C:\Program Files\Java\jre1.8.0_66\bin`
2. Here create an folder called "Server" (without " ")
3. Now go into the `C:\Program Files\Java\jre1.8.0_66\bin\client` folder
4. COPY all data of this folder into the new `E:\Program Files\Java\jre1.8.0_66\bin\Server`

Just to be sure I repeated steps 1-4 with.

5. After that go to `C:\Program Files\Java\jdk1.8.0_66\bin`
6. Here create an folder called "Server" (without " ")
7. Now go into the `C:\Program Files\Java\jre1.8.0_66\bin\client` folder which is in the buffer anyway.
8. COPY all data of this folder into the new `E:\Program Files\Java\jdk1.8.0_66\bin\Server`

Cool it works but there is a java.exe window with the logfile in it, the START /b takes care of that.

Also I reduced the memory settings in the loklak_server\bin\start.bat file as well.

```
START /b java -Xmx1G -Xms1G -server -XX:+AggressiveOpts -XX:NewSize=512M -cp "classes;lib/*" org.loklak.LoklakServer >> data/loklak.log 2>&1 & echo $! > data/loklak.pid
echo "loklak server started at port 9000, open your browser at http://localhost:9000"
```
To bring Loklak to a graceful stop click the command prompt window once a wait, it will disappear.




#### **Installing a Loklak Server on Windows 32 bit.**

### Setting up git on windows
To use the git similar to how we use it on a linux terminal, Go to this [website](https://git-scm.com/downloads) and download the `git` for windows.
Install it step by step as follows:

1. Run the GIT installation executable.
2. After clicking Next you will be asked to agree to the GNU General Public License.
3. Choose desired path `C:\Program Files\Git`
4. On the Select Components page choose `Context Menu Entries` and leave the defaults for the others. Make sure that the `Git gui here` and `Git bash here` are selected under `Context Menu Entries`
5. For PATH environment you can leave the “Use Git Bash only” option. Do not change this except in case you know exactly what you are doing.
6. For line ending conversion you can leave the first option as it is recommended for Windows systems. which is 
`Checkout windows style, commit unix style line endings`
7. Click next and the automatic setup will complete the GIT installation with the selected options.

Now head over to the `Server` folder where the source code for the Loklak server is installed, `Right click` and you'll see an option `Git bash here`, Click on that to open up a git bash prompt. In case you like to use the GUI you can use that too.

### Installing Apache Ant for Windows. (Need more info just a backup of what I have for advanced users)

I modified this blog. [blog](https://www.nczonline.net/blog/2012/04/12/how-to-install-apache-ant-on-windows/)

For Windows XP:
To set environment variables on Windows XP.
Right click on My Computer and select Properties.
Then go to the Advanced tab and click the Environment Variables button at the bottom.

Click System Variables.
Click New.
```
Variable Name JAVA_HOME
Variable Value C:\Progra~1\Java\jdk18~1.0_6\jre
```
For Windows 7: (Think this is for 64 bit will try later on.)
To set environment variables on Windows 7.
Right click on My Computer and select Properties.
Then go to the Advanced tab and click the Environment Variables button at the bottom.

Click System Variables.
Click New.
```
Variable Name JAVA_HOME
Variable Value C:\Progra~2\Java\jdk18~1.0_6\jre
```
Ant is installed.

(When Git source code is updated remove this please)
Contents need to be modified of start.bat in the loklak_server/bin folder.
Also must use task manager to end loklak or reboot. 
Using javaw instead of java there is no command window open all the time.
The ```md data``` was added because script stopped working on my system after I removed curl. 

```
cd ..
md data
START /b javaw -Xmx1G -Xms1G -server -XX:+AggressiveOpts -XX:NewSize=512M -cp "classes;lib/*" org.loklak.LoklakServer >> data/loklak.log 2>&1 & echo $! > data/loklak.pid
echo "loklak server started at port 9000, open your browser at http://localhost:9000"
```


