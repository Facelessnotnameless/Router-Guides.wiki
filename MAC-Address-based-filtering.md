# This will guide you on how to setup MAC address based filtering on your routers!

---

### **_I recommend you follow this guide with a PC / Laptop & have a phone / tablet on hand as well as this will probably be the easiest way to do this._**
---

** I am not responsible for any damage done to your router or device. By following this guide you accept this risk that whatever happens to your router is on you and I am not held liable. **

---

### What does this mean?

MAC address based filtering is when certain devices on a network are put on a list and depending on whether you want to either allow them or deny them access them you can choose either. This is a just a very basic and easy way to effectively kick anyone from a network

### Why would I want to do this?

* Someone hogging all the bandwidth torrenting or downloading updates?

* Someone just plain getting on your nerves and want to f*$& with them?

* Restrict your children's internet and make them do chores?

If the thought "I wish they'd get off the Wi-Fi" ever crossed your mind, then this could be for you!

### Sidenotes:

* Some router's may only filter wireless devices so anything that's connected by ethernet/wired may not be filtered, however some router's may filter both ethernet/wired so your mileage may vary

I have added this table just in case you don't know what something means or what I'm referring to:

| Word / Phrase   |Definition   |Extra Info   |
|-----------------|---|---|
| SSID            |Referes to the Wi-Fi name of your router / the name you see when your connecting your router   | On some router's that have both 2.4Ghz and 5Ghz frequencies this may be split into 2 SSID's and usually denoted, for example, by _2G & _5G   |
| 2.4Ghz & 5Ghz   |Wi-Fi uses 2 frequencies with 2.4 Ghz being the most common   |• 2.4Ghz is usually best for long range and the cost of less link speed <br><br>•  5Ghz is usally better when you are within the same room as the router and you get a faster link speed however it's not good at increased range <br> <br> Some routers may seperate the frequencies so it appears as though a 2.4Ghz device will never be able to see a 5GHz device however I have never seen this  |
| Router          |The device which all your other devices connect to   |You use this to connect to the WiFi and plug in any ethernet devices to get internet access   |
| Clients/Devices |Refers to an actual device that is connected to the router and uses the router to access the  internet  |This could be: <br> • Phones <br> • Laptops <br> • Games consoles <br> • Tablets  |
|ISP              |Internet Service Provider - The company you pay for your internet service   |<br>   |
---

## 1. Accessing the router settings / admin / management page

To begin making any changes, we first need to get access to our routers settings.

Most if not all router's can have their settings page accessed by typing a very simple IP address into your browser's address bar but first we need to figure out what that IP address is.

This is known as the gateway IP.

I will include instructions on how to find the gateway IP on each desktop OS as well for Android & iOS.

Clicking on the OS you are using to get to the correct section:

[Windows](https://github.com/Facelessnotnameless/Router-Guides/wiki/MAC-Address-based-filtering#windows-users)

[Mac OS](https://github.com/Facelessnotnameless/Router-Guides/wiki/MAC-Address-based-filtering#mac-users)

[Linux](https://github.com/Facelessnotnameless/Router-Guides/wiki/MAC-Address-based-filtering#linux-users)

[Android & iOS](https://github.com/Facelessnotnameless/Router-Guides/wiki/MAC-Address-based-filtering#android--ios)

---

### Windows users:

We need to open a command prompt so we can figure out our gatweay IP - this is the IP of our router's settings page.

1. Press Windows button
2. Type in ```cmd```

You should see a black window popup

4. In the window type in ```ipconfig```

You should see a windows similar to this:

![](https://images.pcworld.com/images/article/2011/11/pic4-5233343.png)

You may have to scroll down a bit until you see where it says "Default Gateway" followed by an IP address.

When  I ran this my IP address was:  ```192.168.0.1``` however yours may differ.

```192.168.0.1``` is what I will have to type into the browser address bar

---

### Mac users:

I do not own a Mac so everything I write below is from guides I have found online:

You need to open a terminal similar to command prompt to find your gateway IP.

Opening a terminal:

1. Click on the Finder icon on your dock
2. At the top you should see the Apple logo, then Finder and then some headings such as "File", "Edit", "View"
3. Keep going until you see "Go"
4. Click on it and then you should see "Utilities" with a screwdriver and wrench
5. Then a window will appear a list of icons.
6. Find the one with a black box called "Terminal"
7. Open it

Once you are on the terminal, all you have to do is type or copy/paste this:

```
route get default | grep gateway
```

And it will output a single line called ```gateway: ``` followed by an IP address. It should look something similar to this:

![](http://cdn.osxdaily.com/wp-content/uploads/2011/09/find-default-gateway-address-mac-os-x-610x240.jpg)


This is your gateway IP address which you will type into the browser address bar.

---

### Linux users:

For those using Linux, the instructions are similar to Mac:

1. Open up the terminal / shell and type any of the following and they will output the gateway IP:

```
route -n
```

```
ip route show
```

```
netstat -rn
```

Just in case one command doesn't work, you can try the others.

Once you've run the command you're looking for something which will say "Gateway" and then either next to or below it will be an IP address.

This is your gateway IP address which you will type into the browser address bar.

---

### Android & iOS

If you are following this guide on your phone then to keep it simple you are going to this section - [3. Getting the MAC address -Click me]() and going to part [1. By downloading an app on your phone / tablet]()

After you've followed the that section of the guide read the sidenote and then come back to continue on to the next section

---

## 2. Logging into the settings / admin / management page

You should now have a gateway IP address.

As a reference and so you can follow the guide with me, my IP address is ```192.168.0.1``` however your may differ so change whenever necessary

Once you have your IP address you now need to enter it into your browser, similar to typing an address in address bar such as ```google.com```

I am going to do this using Firefox on my laptop however any modern browser should work.

1. In your browser address bar type in the default gateway IP address of your router
2. Press enter and you should end up at your router's settings page

#### Note:

* On some browser if you just type in ```192.168.0.1``` it may just end up doing a search instead of taking you to your router's settings page. To overcome this type in ```http://``` and then your IP address ```192.168.0.1```. It should look like this:
```
http://192.168.0.1
```


The webpage should at the very least have your router's brand name or ISP's name - that's how you'll know you're at the right page.

4. It should ask you for a username & password - this is not the same as the Wi-Fi  name & password!

To find out this password you will need to physically go to the router and find where it says admin username & password. It's usually located on the box / router itself and near the Wi-Fi name and password - Remember the admin username & password and the Wi-Fi name & password are not the same thing!

#### Note:

*  If you can't find this password then you will need to search on Google
```
find admin name and password of <your router brand name and model>
```

* Usually the admin username is "admin" so all you have to do is find out the password however make sure to check your router physically just in case it differs
* On the rare off-chance your password may also just be blank (you don't have to enter anything) so you can simply just press enter

** If you weren't prompted for a password then this is a huge security issue as anyone can login to the router settings page and make unwanted changes and you should consider setting one**

5. Once you have the admin username & password you need, type it in and login.

Once you have logged in, leave the page be as we now need to find out the MAC addresses of the devices we are going to restrict which we will find out how to do on the next section

---

## 3. Getting the MAC address

There are 3 ways to get the MAC address of a device:


##### 1. By downloading an app on your phone / tablet


There are various apps on the Google Play Store and the Apple App Store which allow you to scan your network and display all the connected devices to it. We are going to be using one of these apps to determine the MAC address of our unlucky victim

This is by far the easiest way to do find the MAC addresses of the devices we are going to restrict. We are going to be using an app called Fing Network Tools to scan our network and display the MAC address of our devices

<a href='https://www.fing.io/'><img alt='Get it on Google Play' src='https://lh3.ggpht.com/jJxMM5TPcztJIMG8yUZLCcWbxocqoAi8ClMomQvfoOC9MNot1U6VQ846oIWJ4qkmnYs=s180' height='100px'/></a>


<a href='https://play.google.com/store/apps/details?id=com.tools.netgel.netx'><img alt='Get it on Google Play' src='https://www.designpieces.com/wp-content/uploads/2016/02/google-play-badge.png' height='50px'/></a>
<a href='https://itunes.apple.com/app/fing-network-scanner/id430921107'><img alt='Get it on Google Play' src='https://www.designpieces.com/wp-content/uploads/2016/02/download-on-the-app-store.png' height='50px'/></a>

Upon opening the app it will immediately start scanning your network and display all currently connected devices. Wait a couple of minutes until the app has done scanning.

The app does a good job of identifying which device is which. Also at this point in the guide you should also have an idea of which device you want to restrict.

1. Once you see the device you want to restrict, click on it in the app.
2. Scroll down and the app will display the MAC address. Either screenshot or make a note of it somewhere.

Make sure the device of which you want the MAC Address of is powered on and connected to the network!

#### Sidenotes:

*  Some routers may have device isolation which may prevent the app from detecting other devices so this method may not work for you

* If you have came from the Android & iOS section when you were trying to determine the gateway IP address then all you have to do is find where it says Router (usually at the top) in the Fing app. It will display an IP address. This is your gateway IP which you will type into the browser. <br> <br> Now go back to section 2

##### 2. Getting the MAC address from the device itself

If the app isn't working for you then another way to get the MAC address of a device  is getting it form the device itself.

Unfortunately I won't be able to cover this here as there are just too many devices to list however if you follow this google search style you should find some guides on how to.

```
find mac address of <name of your device>
```
If you have a less common device and have tried searching for guides and yielded no luck then if you send me a PM or make a reply on the [Reddit](https://www.reddit.com/user/Facelessnotnameless/comments/8rrowe/router_guides/) post then either me or someone may be able to help you

##### 3. Viewing the MAC address from your router

You can also view the MAC addresses from your router however due to the fact that almost every router has different ways on accessing this I won't be advising you on how to do this just in case you mess something up.

---

## 4. Blocking the MAC addresses

Now the moment you've been waiting for! 😈

Once you have the MAC address of your intended target, it's time to block them!

Remember when we logged in to the router settings page? Well we need to go back on that. Unless you've closed it down you can skip this next part

1. Type in either ```192.168.0.1``` or ```http://192.168.0.1``` - Remember to replace this with your own gateway IP!
2. Login

Now here's where it gets tricky. Different router's have different ways of getting to the MAC address based filtering page and some may not even have them at all 😢

Some manufacturers may also refer to them differently as well which can be tricky to find them.

To help make it easier for everyone to find I will provide a table with list of common manufacturers and link you to a page where it shows you how to do this. Also I will be taking the brands and models I received in my Reddit PM's and including them as well.

|Manufacturer   |Link to Guide   |Additional Notes   |
|---|---|---|
|Virigin Media   |https://help.virginmedia.com/system/templates/selfservice/vm/help/customer/locale/en-GB/portal/200300000001000/article/HELP-2436/Setting-up-MAC-filtering-on-your-Virgin-Media-Hub?query=mac   |   |
|TalkTalk D-Link routers   |https://portforward.com/d-link/dsl-3780/   |While it says "Port forwarding Guide" the setps to get to MAC filtering are the same. <br> When you get to Step 3 you should be on the "Advanced "tab. <br> On the left there will be tabs such as "Parental Controls", "DMZ (Exposed Host)" etc. <br> What you need to is click on each tab until you get to the MAC address filtering page and it should be self explanatory from there. |

If your brand / model isn't listed or the links are out of date then please PM or open an issue.

Reddit: [Facelessnotnameless](https://www.reddit.com/user/Facelessnotnameless/comments/8rrowe/router_guides/)