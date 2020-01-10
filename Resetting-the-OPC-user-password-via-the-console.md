TLDR - How to set the OPC user account of an Oracle Linux hosted in OCI. 
<h2>Connect and enter the GRUB menu</h2>
By default, the OPC or UBUNTU user accounts created when you build an instance using an Oracle provided image have no password. If you need to login with a user account for any reason the following process will allow you set a password via GRUB
To start open an SSH serial console connection to your instance. For help opening an instance see the following -

[Use an SSH Serial Console connection to connect to the Console of an OCI instance](https://github.com/Kevinm-Oracle/Support_Knowlege/wiki/Use-an-SSH-Serial-Console-connection-to-connect-to-the-Console-of-an-OCI-instance)

With your serial console connection open, you want to open your instance in the OCI web management console and restart it, by clicking on the <strong>Reboot</strong> button.
After you click Reboot go back to the terminal window and click on it to make it the active application. You'll see the Linux stop and reboot routine scroll past the console eventually you'll see the GRUB menu - From the GRUB menu take the following steps:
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