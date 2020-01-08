<strong>TLDR -</strong> You followed the directions to create a Serial console connection but it failed, now what?  Break the command apart for troubleshooting, plus a list of issues and answers at the end
<h2> Following the directions</h2>
<a href="https://blogs.oracle.com/cloud-infrastructure/simple-console-connections-for-windows-administrators" target="_blank" rel="noopener noreferrer">Mr. Steve Nelson @ Oracle wrote some brilliant directions covering how to create a serial console connection</a> in OCI. Steve's directions cover how to create a private and public key pair in putty, how to create the console connection in the OCI web console, how to modify the command, and how to connect with VNC. 90% of the time this works every time. Out of the other 10% of the times, customers end up calling my team and asking for help often. In my year with OCI support, I've seen a number of failures with the commands. Enough to have come up with a list of common errors, and some basic troubleshooting suggestions.

<img class="alignnone size-full wp-image-12405" src="http://www.happymillfam.com/wp-content/uploads/2019/12/ItWorked.jpg" alt="ItWorked.JPG" width="1183" height="492" /> What it looks like when it works.  YEAH!! it worked we love that.[/caption]
<h2>Common troubleshooting - break up</h2>
First, you should understand some PowerShell basics and what the command provided by Oracle is doing. If we break the command down what it is doing is creating two ssh tunnels to OCI as follows:
<ol>
 	<li>The first tunnel establishes a connection to the serial console endpoint in the datacenter.  //<em>starts like this</em>// <strong><em>Start-Job { Echo N | plink.exe -i c:\bob\key.ppk -N -ssh -P 443 -l ocid1.instanceconsoleconnection.oc1.eu-frankfurt-</em></strong></li>
 	<li>The second tunnel goes through the first tunnel connecting to the instance creating a connection between a local VNC server listening on port 5900 and the remote instance. //<em>starts after the sleep command with</em> //<em><strong>plink.exe -i c:\bob\key.ppk -N -L 5900:localhost:5900</strong></em></li>
</ol>
The first tunnel connect is run as a powershell job -<em><strong> Start-job -</strong></em> If anything goes wrong in the job you do not see it in the PowerShell windows you're working in because it's run as a job in a bubble. Hence our number one troubleshooting tool is to break the command in half and create the first tunnel outside of the <em><strong>start-job</strong></em>. When we split the command out we can interact with the first command and enter keyphrases or say yes to store the key or we can see errors. Basically we stop hidding the problem. See below Example how the command looks after you receive it from Oracle and fix the key path, then how it would look split into sections.

<strong>The command provided // What the command should look like</strong>
<pre>Start-Job { Echo N | plink.exe -i c:\bob\key.ppk -N -ssh -P 443 -l ocid1.instanceconsoleconnection.oc1.eu-frankfurt-1.antheljrsdy6wiqcywr52u7zkjum5fh6mqqxnvq5mnkl7xtkfnhg34caw7ha -L 5905:ocid1.instance.oc1.eu-frankfurt-1.abtheljr4ixfhqm6g4da54ks2yjaxadmap47g3veaze2gici644alkihukga:5905 instance-console.eu-frankfurt-1.oraclecloud.com }; sleep 5; plink.exe -i c:\bob\key.ppk -N -L 5900:localhost:5900 -P 5905 localhost -l ocid1.instance.oc1.eu-frankfurt-1.abtheljr4ixfhqm6g4da54ks2yjaxadmap47g3veaze2gici644alkihukga</pre>
For troubleshooting, you break the command in half and run it in two separate admin PowerShell sessions. You run command 1, wait a few seconds after it is up, then run the second command in a seperate window.

<strong>Command 1 to establish the tunnel to the datacenter</strong>
<pre>plink.exe -i c:\bob\key.ppk -N -ssh -P 443 -l ocid1.instanceconsoleconnection.oc1.eu-frankfurt-1.antheljrsdy6wiqcywr52u7zkjum5fh6mqqxnvq5mnkl7xtkfnhg34caw7ha -L 5905:ocid1.instance.oc1.eu-frankfurt-1.abtheljr4ixfhqm6g4da54ks2yjaxadmap47g3veaze2gici644alkihukga:5905 instance-console.eu-frankfurt-1.oraclecloud.com</pre>
<strong>Command 2 to create the VNC endpoint - taken from after the sleep.</strong>
<pre>plink.exe -i c:\bob\key.ppk -N -L 5900:localhost:5900 -P 5905 localhost -l ocid1.instance.oc1.eu-frankfurt-1.abtheljr4ixfhqm6g4da54ks2yjaxadmap47g3veaze2gici644alkihukga</pre>
[caption id="attachment_12409" align="alignnone" width="1186"]<img class="alignnone size-full wp-image-12409" src="http://www.happymillfam.com/wp-content/uploads/2019/12/splitcommand.jpg" alt="splitcommand.JPG" width="1186" height="466" /> The commands split out in two separate PowerShell windows - Make sure you hit return you have to hit return or the local VNC endpoint will not start listening.[/caption]
<h2>Running list of errors and common solutions</h2>
The following is a list of common issues and their solutions. I'll update the list with new issues as I run into them. If you run into something not in this list leave a comment and I will add it to the list.
<ul>
 	<li><strong><span id="tab_viewSR_3-21735279951_conversationTop_4_NaN_4_activityComments" class="conversationContent forcewrap" data-bind="mosId: {},parseText: activityComments, regExpFns:$parent.conversationRegExp.regExpFns, regExpFnThis:$parent.conversationRegExp.regExpFnThis, regExpFnArgs:[$parent.header.data()],visible: activityComments().length &gt; 0">Unable to open connection: Host not found</span> -</strong> This is often caused by something going wrong with the first tunnel. Problems and Solutions as follows:
<ul>
 	<li>The path to the PPK file had spaces in it and was no blocked off with "" - Example | <em>-i c:\bob is great\bob.ppk</em> should be <em>-i "c:\bob is great\bob.ppk"</em></li>
</ul>
</li>
</ul>
<img class="alignnone size-full wp-image-12407" src="http://www.happymillfam.com/wp-content/uploads/2019/12/ForgotQuotes.jpg" alt="ForgotQuotes.JPG" width="1185" height="417" /> Added a space to the file path. Did not work without quotes "" around the file name because that is how PowerShell works[/caption]
<ul>
 	<li><span id="tab_viewSR_3-21735279951_conversationTop_4_NaN_4_activityComments" class="conversationContent forcewrap" data-bind="mosId: {},parseText: activityComments, regExpFns:$parent.conversationRegExp.regExpFns, regExpFnThis:$parent.conversationRegExp.regExpFnThis, regExpFnArgs:[$parent.header.data()],visible: activityComments().length &gt; 0"><strong>FATAL ERROR: Network error: Connection refused -</strong> There was an error running the first command. Problems and Solutions as follows:
</span>
<ul>
 	<li>The path to the PPK file was incorrect, or the file name was wrong - Different error then no quotes on a path with spaces</li>
 	<li>The PPK file does not have a correctly formatted key. The key is bad, or the key has a passphrase and Powershell never asked you to provide it - I'm providing a working public and private key pair you can use for testing. <a href="http://www.happymillfam.com/wp-content/uploads/2019/12/keys.zip" target="_blank" rel="noopener noreferrer">Click here to download the key pair I used for all of the screenshots.</a></li>
</ul>
</li>
</ul>
<img class="alignnone size-full wp-image-12408" src="http://www.happymillfam.com/wp-content/uploads/2019/12/badkeywrongname.jpg" alt="badkeywrongname.JPG" width="1186" height="450" /> The first one I added an A to the end of the key file breaking the key. The second one I used a bad filename.[/caption]
<ul>
 	<li><strong>VNC reports connection refused by localhost -</strong> You're trying to connect to 127.0.0.1:5900 or Localhost:5900 in VNC and the connection is refused.  <span id="tab_viewSR_3-21735279951_conversationTop_4_NaN_4_activityComments" class="conversationContent forcewrap" data-bind="mosId: {},parseText: activityComments, regExpFns:$parent.conversationRegExp.regExpFns, regExpFnThis:$parent.conversationRegExp.regExpFnThis, regExpFnArgs:[$parent.header.data()],visible: activityComments().length &gt; 0">Problems and Solutions as follows:</span>
<ul>
 	<li>Most often caused by running the SSH connection command instead of the VNC connection make sure your command has a 5900 in it somewhere. Go back to the OCI web console and obtain the correct command.</li>
</ul>
</li>
 	<li><strong>VNC reports  "<span id="tab_viewSR_3-22007848751_conversationTop_16_NaN_4_activityComments" class="conversationContent forcewrap" data-bind="mosId: {},parseText: activityComments, regExpFns:$parent.conversationRegExp.regExpFns, regExpFnThis:$parent.conversationRegExp.regExpFnThis, regExpFnArgs:[$parent.header.data()],visible: activityComments().length &gt; 0">Sorry, loopback connections are not enabled</span>"</strong> - You're trying to connect to Localhost:5900 in VNC and it reports loopback connections are not enabled. <span id="tab_viewSR_3-21735279951_conversationTop_4_NaN_4_activityComments" class="conversationContent forcewrap" data-bind="mosId: {},parseText: activityComments, regExpFns:$parent.conversationRegExp.regExpFns, regExpFnThis:$parent.conversationRegExp.regExpFnThis, regExpFnArgs:[$parent.header.data()],visible: activityComments().length &gt; 0">Problems and Solutions as follows:</span>
<ul>
 	<li>This is a setting inside of your VNC client blocking access to the name Localhost. The workaround for this, that works with most VNC clients, is to replace <strong>LocalHost</strong> with<strong> 127.0.0.1</strong></li>
</ul>
</li>
 	<li><span id="tab_viewSR_3-21735279951_conversationTop_4_NaN_0_activityComments" class="conversationContent forcewrap" data-bind="mosId: {},parseText: activityComments, regExpFns:$parent.conversationRegExp.regExpFns, regExpFnThis:$parent.conversationRegExp.regExpFnThis, regExpFnArgs:[$parent.header.data()],visible: activityComments().length &gt; 0"><strong>CategoryInfo : ObjectNotFound: (plink.exe:String) [], CommandNotFoundException ||+ FullyQualifiedErrorId : CommandNotFoundException -</strong> The command Plink is not found on your instance. <span id="tab_viewSR_3-21735279951_conversationTop_4_NaN_4_activityComments" class="conversationContent forcewrap" data-bind="mosId: {},parseText: activityComments, regExpFns:$parent.conversationRegExp.regExpFns, regExpFnThis:$parent.conversationRegExp.regExpFnThis, regExpFnArgs:[$parent.header.data()],visible: activityComments().length &gt; 0">Problems and Solutions as follows:</span></span>
<ul>
 	<li>PLINK.EXE is not found in your session because the putty install folder is not in your folder path. Change your directory to a directory with PLINK.EXE in it. or add the folder to your path statement.</li>
</ul>
</li>
</ul>
