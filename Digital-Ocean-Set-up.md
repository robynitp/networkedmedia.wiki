##Part I: Web

1. Get the [GitHub Student Developer Pack](https://education.github.com/pack), which gives you a $100 credit at Digital Ocean
1. Sign up with Digital Ocean
1. Create a new droplet:
  * Choose the smallest ($5/month) size
  * Choose a region close to you ... for instance, New York.
  * In "Select Image" go to the "Applications" tab and choose "node-v0.10.30 on Ubuntu 14.04" (the version numbers may change). *Note: disregard the other tabs. Make sure the Applications tab is visible when you click "create droplet"* 
  * Click "Create Droplet"

![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/digital_ocean_create_droplet.png)

##Part II: Command Line

1. Look for an email from Digital Ocean with the credentials for your newly created droplet. You will get an IP address, and a password. The default username is always "root".
1. Using Terminal on Mac (or PuTTY on Windows) you can connect to your droplet. Digital Ocean makes you log in this way first and change your password before you can do anything else. In a terminal window, type:

   `ssh root@YOUR.IP.ADDRESS`
    
    Instead of *YOUR.IP.ADDRESS*, type the IP address from the Digital Ocean email -- it is a series of numbers separated by dots.
1. If you get a question about "RSA key fingerprint", say "yes"
1. Type the password from the email. Then once logged in, it will prompt you for the password once more and ask you to choose a new password. Remember your new password!
1. Make sure node is installed. Type:

   `which node`
   
   You should get something like `/usr/local/bin/node` in response. If you get no response, it means node is not installed. You may need to re-create your droplet or [install node manually](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server). 

##Part III : FTP (Cyberduck or other FTP Client)

We've connected to our server via the command line. Now we'll use a handy tool that makes it easy to upload files to our server. The method for uploading and downloading files we're using is called FTP, or **File Transfer** Protocol. There are many different applications that let you connect via FTP, just like there are many different applications that let you connect to email (Outlook, Mail, etc). One such FTP application, aka [FTP client](http://en.wikipedia.org/wiki/Comparison_of_FTP_client_software), is [Cyberduck](https://cyberduck.io/). Download it.

1. In Cyberduck, click "Open Connection"

   ![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/cyberduck_open_connection.png)

1. From the dropdown at the top, choose "SFTP (SSH File Transfer Protocol)"
1. Fill in the following details:

     * Server: Your IP address, from above
     * Username: root
     * Password: new password you created in Part II

   ![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/cyberduck_connect.png)

1. Once connected, you'll see, by default, the contents of the "root" folder on your server. There is nothing in the folder yet. To upload files here, drag them into this window.
   ![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/cyberduck_connected.png)

For future logins, you can store the login details in Cyberduck as a [bookmark](https://trac.cyberduck.io/wiki/help/en/howto/bookmarks). See the [Cyberduck help docs](https://trac.cyberduck.io/wiki/help/en) for more info on using Cyberduck.