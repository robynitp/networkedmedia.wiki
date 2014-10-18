Welcome to the Networked Media wiki!

## Digital Ocean Set up
**Part I: Web**

1. Get the [GitHub Student Developer Pack](https://education.github.com/pack), which gives you a $100 credit at Digital Ocean
1. Sign up with Digital Ocean
1. Create a new droplet:
  * Choose the smallest ($5/month) size
  * Choose a region close to you ... for instance, New York.
  * In "Select Image" go to the "Applications" tab and choose "node-v0.10.30 on Ubuntu 14.04" (the version numbers may change). *Note: disregard the other tabs. Make sure the Applications tab is visible when you click "create droplet"* 
  * Click "Create Droplet"

![](https://raw.githubusercontent.com/robynitp/networkedmedia/master/docs/img/digital_ocean_create_droplet.png)

** Part II: Command Line

1. Look for an email from Digital Ocean with the credentials for your newly created droplet. You will get an IP address, and a password. The default username is always "root".
1. Using Terminal on Mac (or PuTTY on Windows) you can connect to your droplet. Digital Ocean makes you log in this way first and change your password before you can do anything else. In a terminal window, type:

   `ssh root@YOUR.IP.ADDRESS`

But instead of *YOUR.IP.ADDRESS* type the IP address from the Digital Ocean email -- it is a series of numbers separated by dots.