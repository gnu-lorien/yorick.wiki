# Mobile first

Any page that we designed needs to work on mobile browsers first. There shouldn't be any feature inaccessible to mobile users. In order to help maintain this, we avoid making decisions about layout in javascript. We use css with screen definitions to alter the display

# Generic on the Backend. Specific on the Frontend

As far as Yorick's backend is concerned, each character is just a series of texts and simpletraits. We should work hard to maintain this general model. Business logic belongs in either the cloud javascript or on the front-end. The Parse backend should be left be as dumb of a storage unit as possible.

# Color Themes

The coloration model we use is jQuery mobiles. Any color schemes should fit that model. You can create schemes here: https://themeroller.jquerymobile.com/. There are no sacred cows on the color spectrum other than this.

# Coding Style

Where possible try to use the coding style of the surrounding blocks of code. If we ever truly have a conflict about this we'll add commit-hooks that enforce a style. It's not worth arguing about. We'll simply enforce it with a script.