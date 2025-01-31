To enable OQRS, edit station location and enable it there. 
If you want email alerts, enable it. Remember that this needs a setup under Admin -> Global Options and Email.
To include any special information regarding QSL'ing, add this under OQRS text. 

To handle OQRS requests, go to user dropdown (the one with your callsign) and go to OQRS Requests.

OQRS that match, are automatically added for QSLPrint. These can be printed/exported under Print Requested QSLs.

Grouping is now possible, so that a search can be done in all station locations with OQRS enabled.

Go to Admin -> Global options -> OQRS to enable.

A global OQRS text can be set under options too. This text is displayed on top of the OQRS page.

Link for the OQRS page is https://<wavelog-url/index.php/oqrs.

## Add iframe of OQRS Request

Simple iFrame Widget which can be placed in a QRZ.com Bio or on any other website which allows iframes
image:



To use this widget place it somewhere with this iframe code:

`<iframe name="iframe" src="[WAVELOG URL]/widgets/oqrs/[CALLSIGN]" height="220" width="670" frameborder="0"></iframe>`

Important

Due the fact that this HTML is not responsive yet I recommend to stick with height="220" width="670" in the iframe. You may have to play a little bit with these settings to find the right spot.
Options

The Widget is customizable. Currently available options:

* `theme`

Choose the theme widget with one of the themes in Wavelog
Example: `theme=darkly`

* `slug`

The Widgetlogo is a link which shows per default on Wavelog's Github Repo (https://github.com/wavelog/wavelog). You can set your public view page instead by defining the public slug of the particular logbook.
Example: `slug=hb9hil`

To add options just place them as GET parameter in the URL like this:

`[WAVELOG URL]/widgets/oqrs/[CALLSIGN]?theme=darkly&slug=hb9hil`
