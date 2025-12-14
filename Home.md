Welcome to the PM4K (Plex Media 4K Kodi Add-on) Wiki.

My instructions are not going to be written formally. I am going to talk in spoken word, and you can just follow along. I will walk you through setting up PM4K on Kodi

I am aware that many of you have various Kodi setups tailored to your use case. For example, CoreELEC and LibreELEC are forks of Kodi that are designed for home theater setup. But the way I am writing these instructions is entirely based off of setting up a native Kodi build. Nothing fancy. But the instructions will work for _everyone_. As an owner of an Ugoos box, I am aware certain aspects of setup are easier, but you will arrive at the same results in any case if you follow my instructions.

OK, lets get started. Just for the record: Kodi is designed best for TV Screens, not laptops, PCs, phones, etc. You can still use Kodi on all of these devices but the user experience will be more challenging.

That being said, install Kodi wherever it is supported. Once installed, open it up. You may get a popup message saying Kodi needs to access your filesystem or something to that effect. Follow along with that and enable access to everything it needs access to.

In the upper left corner you will see a cog wheel button (settings). Navigate there and select.

You are now in settings. Go to System. In System, at the very bottom of the page you'll see another cog wheel that says Basic, select it until the cog wheel says Expert. Then once you have expert settings menu enabled, go to Add-ons within the same system menu. Within the Add-ons menu, go down to where it says "Unknown Sources". It is set to off. Toggle it on. Say yes to the warning message. You will now see something that says "-Update official add-ons from" change it from "Official repositories (Default)" to "Any repositories"

Back out of the system menu either by using your remote control back button or if you're using mobile, tap the Settings/System and go back to the main settings page.

Now go to the File Manager settings menu. You will see a two-pane file System.
You should see an option that says "Add Source". Select it.

An Add File Source menu will now appear. Navigate to where it says "Browse". Select it. Now scroll down to where it says "Add Network Location". Select that. Under protocol, you are going to keep hitting select or tap until you specifically see "Web server directory (HTTPS)"
Go to Server address and verbatim enter in "pm4k.eu/" Hit OK. Unable to connect message pops up. Hit yes. Now in the "Browse for new share" menu, you should see your entry that now says "https://pm4k.eu/:443" We're going to clean it up by scrolling up to it. Make sure it's highlighted. Now long press your remote or tap and hold down, you should see a tiny menu that says "Edit network location" Select. You're back in the same menu except this time, you're going to DELETE the remote path contents. If you see :443, select it, and with the keyboard backspace, delete it. Click OK on keyboard menu. Then click OK again on Browse for file share menu. You should be back in the Edit file source menu and https://pm4k.eu/ should be highlighted. Go down to where it says "Enter a name for this media source." And select the text bar and put "PM4K" or whatever you wish. Hit OK. Now whatever you named the source should appear in the file manager, and you should select the folder and inside it you should see a zipfile labeled "repository.dontpanic-0.x.x.zip" That means you did it correctly.

Back out of the file manager menu and you should see right next to it an option called add-ons. Go down to where it says "Install from zip file"
A menu should pop up and one of the options SHOULD say "https://pm4k.eu/" Select it. And then you should see "repository.dontpanic-0.x.x.zip" Select it and hit OK. You should see some sort of quick notification pop up on the top right saying the repository was added.

Then from there, go to "Install from repository" and then in that menu, select Don't Panic, then go to Video Add-ons, then select "Plex". A menu with a bunch of info on the app will show up. Look for the install button. It will tell you dependencies need to be installed. Hit OK. NOTE: If you receive errors about installing dependencies, and therefore are unable to install Plex, what worked for me was using my remote and pressing the Left button on the scroll wheel (or handswipe from edge of device from left side of screen) to bring up a pop-up menu and selecting check for updates. If nothing happens you are good to go and PM4K Plex will be installed!!! If I were you, I would stay in this Video Add-ons menu and long press on Plex and wait for a menu to pop up that says "Add to Favorites"

Now that it's installed, you can either select Plex from the Video Add-ons menu and then select Run in the bottom left, or you can navigate back to your Kodi home page over to Favorites. And from there you select the Plex icon. 

However you choose to run Plex, you NOW have Plex installed (Yay!) so when you open it up, if you already have an account (You should entirely set up Plex account on a different device if you don't, and that's beyond the scope of this tutorial) Sign in. Go to plex.tv/link and enter in your 4 digit or letter code. And you should now have access to all of your libraries that you've selected to display. 

I will update this Wiki with screenshots, and I will provide tutorials on how to setup McFontFace for subtitle fonts of YOUR CHOICE. And! I will help you setup Plextuary if you want it to look like mine!