<strong>TLDR -</strong> Fresh Linux instance created on Oracle Cloud does not come with a password. You're expected to login with a certificate the first time. The following covers resetting the password via console allowing you to login to the instance via the console.

<h2>Connecting to the Instance Console</h2>
I'm assuming you've created a fresh Linux instance and wish to login to the instance via password, but you are unable too because the OPC user has no password to start with. To set the password the first time you need to connect with a serial console connection. For the purpose of writing this, I created a fresh instance called Happy_Public.

<h2>Step 1. Open your Happy instance and click Create Console Connection.</h2>

![](https://raw.githubusercontent.com/Kevinm-Oracle/Support_Knowlege/master/Images/Screen-Shot-2019-03-07-at-10.33.46.png)

If you don't already have a key pair you'll need to generate one. In a bash shell run <strong>SSH-KEYGEN</strong> to generate public and private key pair files. In the following image, I generate the key by running <strong>ssh-keygen</strong> from the <strong>/.ssh</strong> folder under my user folder. The only input I'm providing is a file name and a key phrase. You can see there are two files generated in the folder. <strong>HappyKey</strong> the private key, and <strong>HappyKey.pub</strong> the public key. Drag the public key file into the cert box of the <strong>Create Console Connection</strong> box and click <strong>Create Console Connection</strong>.

![](https://raw.githubusercontent.com/Kevinm-Oracle/Support_Knowlege/master/Images/Screen-Shot-2019-03-07-at-10.44.45.png)

Click on the three dots next to your console connection and select <strong>Connect with SSH</strong>. For me, I'm on MAC, so I select <strong>Linux/MAC OS</strong>. You could use this same command on Windows if you download and install Ubuntu from the Microsoft store, or you the enable the Linux for Windows bash console. Click the <strong>Copy</strong> button to copy the connection string.

![](https://raw.githubusercontent.com/Kevinm-Oracle/Support_Knowlege/master/Images/Screen-Shot-2019-03-07-at-10.50.21.png)

The string you copy will not work based on the steps in this post. You have to modify the string with the proper path to yout private key.  To present the key from a file you have use <strong>-i</strong> option for the SSH command to present the key from a file. You need to add a <strong>-i</strong> in two places. Below you can see what you get, and what it looks like after you've added the <strong>-i</strong> and fixed the command.
<pre>ssh -o ProxyCommand='ssh -W %h:%p -p 443 ocid1.instanceconsoleconnection.oc1.eu-frankfurt-1.abtheljrqv7ik67grjhndbli35hokibguij6ui72uk26lbaryisthk6h5rwa@instance-console.eu-frankfurt-1.oraclecloud.com' ocid1.instance.oc1.eu-frankfurt-1.abtheljrgiyd4ccauxi2iybpq7b7uolaergswsfa3dcexwqn5jb62bpqlkvq

ssh<strong> -i ./.ssh/HappyKey</strong> -o ProxyCommand='ssh -W %h:%p -p 443 <strong>-i ./.ssh/HappyKey</strong> ocid1.instanceconsoleconnection.oc1.eu-frankfurt-1.abtheljrqv7ik67grjhndbli35hokibguij6ui72uk26lbaryisthk6h5rwa@instance-console.eu-frankfurt-1.oraclecloud.com' ocid1.instance.oc1.eu-frankfurt-1.abtheljrgiyd4ccauxi2iybpq7b7uolaergswsfa3dcexwqn5jb62bpqlkvq</pre>

<h2>Next Step. Take the fixed SSH string above and paste it into a console window.</h2>
I've used this key before so it did not ask me for the passphrase in the screen capture. The first time you use the key you'll need to enter the passphrase. You'll also not see the login prompt until you hit enter a few times to get the attention of the console. Now we have a console connection where we could login with the OPC default user account. If only we knew the password. Sad face we don't know what the password is yet.

![](https://raw.githubusercontent.com/Kevinm-Oracle/Support_Knowlege/master/Images/Screen-Shot-2019-03-07-at-11.07.01.png)

<h1>Resetting the OPC user password via the console</h1>
With your open console connection, you want to go back to the webpage where you built the console connection and reboot your instance, by clicking on the <strong>Reboot</strong> button.
Once you click Reboot go back to the terminal window and click on it to make it the active application. You'll see the Linux stop and reboot routine scroll past the console eventually you'll see the GRUB menu - From the GRUB menu take the following steps:
<ol>
 	<li>As soon as you see the GRUB boot menu, use the up/down arrows to stop the process, enabling you to use the boot menu.</li>
 	<li>In the boot menu, highlight the top item in the menu, and press <strong>e</strong> to edit the boot entry.</li>
 	<li>In edit mode, scroll down until you reach the line that starts with either <strong>linuxefi </strong>and add the following to the line: <em><strong>init=/bin/bash</strong></em>
</li>

![](https://raw.githubusercontent.com/Kevinm-Oracle/Support_Knowlege/master/Images/Screen-Shot-2019-03-07-at-11.55.30.png)

<li>You don't need to save the file. Reboot the instance using keyboard shortcut <strong>CTRL+X</strong>.</li>
 	<li>After the instance has rebooted, you'll see the Bash prompt - Now you have cosmic powers to the instance, play safe and only do what you understand. Maybe even take a snapshot before if you care about the instance.</li>
 	<li>Run the following command to load the Linux policies to preserve the files you're about to modify: <em><strong>/usr/sbin/load_policy -i </strong></em> //NOTE// If you skip this step you will not able to login to your instance via SSH or console and you'll be sad.</li>
 	<li>The following command will remount the root partition into read and write mode so you can modify the password files :<em><strong> </strong></em><em><strong>/bin/mount -o remount, rw /</strong></em></li>
 	<li>The following command will reset the password of the OPC default user account: <em><strong>sudo passwd opc</strong></em></li>
 	<li>After the password has been reset you're done. Reboot the machine with the following command : <em><strong>sudo reboot -f</strong></em></li>

![](https://raw.githubusercontent.com/Kevinm-Oracle/Support_Knowlege/master/Images/Screen-Shot-2019-03-07-at-11.58.58.png)

</ol>
Now you've done all of the needful and you should be to login to your Linux instance from the console after the reboot. YEAH!!! life is good happy Linux stuff doing is now in your future.

![](https://raw.githubusercontent.com/Kevinm-Oracle/Support_Knowlege/master/Images/Screen-Shot-2019-03-07-at-12.01.21.png)