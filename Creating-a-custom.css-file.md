The custom.css file in the default and provided example dark-theme is a list of overrides that will change the color elements of the theme. The Munki Theme Maker app has a GUI interface that will let you choose the colors for the following elements. 

1. Background Color
2. Sidebar Font Color
3. Featured Font Color
4. Featured Area Background Color
5. Button Background Color
6. Button Text Color
7. Drop Shadow

The way the script changes the colors is by SED search and replace which works like any normal search and replace. CSS colors are added in 2 ways for font colors they are shows in this format.

color: #000000;

and for background color, they are shown in this format

background-color: #000000;

This is just an example of how CSS code for colors is formatted, disregard the HEX code. There are predefined Hex Codes and CSS markup that the script will look for when doing its search and replace. The following search terms associated with each of the 6 color options in the GUI interface are as follows. 

1. Background Color

> #c8d6e5

> This color above if placed into any color element will be replaced by the user's chosen Background color. 

2. Sidebar Font Color

> #718093

> This color above if placed into any color element will be replaced by the user's chosen Sidebar Font color. 

3. Featured Font Color

> #eeeeee

> This color above if placed into any color element will be replaced by the user's chosen Featured Font color. 

4. Featured Area Background Color

> #7f8fa6 and or #dcdde1

> This color above if placed into any color element will be replaced by the user's chosen Featured Area Background color. 

5. Button Background Color

> background-color: white !important;

> The entire string, as shown above, is what will be replaced by the users chosen Button Background Color

6. Button Text Color

> color: #fff !important;

> The entire string, as shown above, is what will be replaced by the users chosen Button Text Color

7. Since there are many ways to implement drop shadow and each person's drop shadow tastes and style are different we added a basic CSS shadow rule and commented it out in the appropriate areas. When that element is selected the comments are removed and the shadow is revealed. Adding /* and then */ around your shadow code will be enough to enable or disable shadows via the app. 

Now that you know what the search and replace strings are you can simply create an override custom.css file based on the rules outlined in the following CSS files. 

1. WebResources
* base.css
* detail.css
* updates.css

Each of these files contains CSS rules for Managed Software Update. They are named accordingly. For our dark-theme we stole clips of CSS code from each of these and compiled them, alphabetically into the custom.css file you see in the dark-theme folder and then we added the placeholder colors where we wanted our app to make those colors customizable. 

When making overrides its important to know that adding !important to the end of each element you want to override is key to making sure that the new CSS file properly overrides the CSS in these 3 CSS files.  