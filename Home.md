You might have wondered that, how to host your website on **Tor Browser**, the *Hackers' safe heaven* to remain anonymous by concealing identity and communicating through an encrypted passage! Or you just want to see, how your website looks with that pretty and awesome `.onion` extension instead or cliched `.com or .org`.



If you are looking for a safest way to host your website on **Tor Browser**, GNU/Linux is your best choice. No matter what distro you use, just make sure you are using GNU/Linux or BSD systems. So I'm using my Linux machine for the demonstration here. Hands down!


# 1. Install **Tor unit**.
         
**First things first, get the root access! Use `sudo -i`, enter your password and we are good to go. Moving on...**

Yes you heard that right, install Tor unit or unit package on your Linux system, not the Tor-Browser(yet or not in this context), if you are using Debian based systems, such as Ubuntu, Linux Mint, Elementary OS or any other, use `apt install tor`, unit package will be installed. If you are using Fedora based systems, use `dnf install tor` or `yum install tor`. 

# 2. Navigate to /etc/tor.

By now if you have installed tor package correctly, it's time to move on to the next step; navigate to /etc/tor directory using `cd /etc/tor`, then use your favorite text editor(Vi, Vim, Micro, Emacs etc,.) to open `torrc` file, navigate to the extreme bottom and add 
```c
HiddenServiceDir /var/lib/tor/hidden_service
HiddenServicePort 80

```
Now it's time to check your IP address, open another terminal or tab, and type `ifconfig`. Next, select your local IP; which is next to `inet`, looks something like `192.168.0.104`(it maybe be different for you), copy that and paste next to `HiddenServicePort 80`, and add `:80`, next to it. After doing so, it should look something like `HiddenServicePort 80 192.168.0.104:80`. Now save the file and quit.

*Caveat* : __You can have your own private server and configure the website with whatever the IP you like, this guide is just for the demonstration.__

# 3. Start the services.

Now, we have completed modifying the files that we need. Start tor and apache2 services by typing,
 
```c
systemctl start tor
systemctl start apache2
```
# 4. Go check out your URL!

Navigate to `/var/lib/tor/hidden_service` and open the file `hostname`, the long and weird string of characters with the `.onion` extension is your website's URL on Tor Browser.

# 5. Download Tor Browser.

Just [download](https://www.torproject.org/download/) Tor Browser.

# 6. Navigate to /var/www/html.

In the /html folder, you can add your files and design the website as per your requirement.

# 7. Host your website.

Open your Tor browser and add the URL that you copied from `/var/lib/tor/hidden_service/hostname`, now your website is up and running in **The Onion Router**. _Happy Torring :)_






### ### 
