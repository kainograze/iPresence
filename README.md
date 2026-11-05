<h1 align="center"> iPresence </h1>
A jailbreak daemon that runs a mini Discord client in the background to set your status as your iPod/Music app activty with the help of a Springboard tweak.
<hr>
<h3> Version </h3>
Current version is 1.1.0, has fixed some bugs.
<h3> Requirements </h3>
Minimum IOS version of 5.0, iPod/Music app installed, jailbreak
<h3> Installation </h3>
<ol>
<li>Install the .deb package found on <a href="https://github.com/kainograze/iPresence/releases">realease</a> by copying them to /var/root/Media/Cydia/AutoInstall/. </li>
<li>Restart your device. </li>
<li>Set you Discord token in the iPresence app. Turn the "Show as Discord status" switch on.</li>
<li>If the daemon doesn't start working right away, restart your device one more time.
</ol>
Note: Cydia might complain of it being a half-installed package or incomplete install. Just ignore it. It isn't gonna affect the daemon.
<br/>
<i>Always install the latest version. Old versions are unstable and will cause bugs.</i>

<h3> Build </h3>
If you are someone who came to this git hub page solely to install iPresence, you can ignore these instructions.
<br/>
Use clang to compile the helper and the daemon, and command line xCode for the IPA. You can find the commands to build each application commented in their main classes. xCode version used for this project is 5.1.1.