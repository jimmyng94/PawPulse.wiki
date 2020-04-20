# Website Architecture
The PawPulse website was designed to present the data acquired from the hardware in real-time. The website is built from three files and utilises three different scripting languages HTML, JavaScript and CSS. The three files used to create the website are:
* Index File (index.html)
* Live Data File (liveData.html)
* Styling File (style.css) 
Each file is discussed below, and their main sections of code explained.

## Index File
### Description 
The Index file acts as the home page for the PawPulse website. This page displays information about the project in a professional manner and includes common website features such as a navigational menu, social media links and contact information. This file was built solely using HTML and was styled using CSS.  
### HTML Code
HTML is a common web-development language used for defining the initial layout and static content of a web-page. This section will walk-through the HTML code used within the Index file. The code explained here also relates to most of the HTML code used within the Live Data file.

#### File Format
The standard HTML format used for the PawPulse Index file is given below:
```
<!DOCTYPE html>
<html>

  <head>
  </head>
  
  <body>
    <header></header>
    <main></main>
    <footer></footer>
   </body>
   
</html>   
```
The `<html></html>` tags contain all the HTML code.

The `<head></head>` tags contain information such as the title, metadata and stylesheet links.

The `<body></body>` tags contain all the content that is displayed on the page.

The `<header></header>` tags contain the top navigational menu.

The `<main></main>` tags contain the main content that is displayed.

The `<footer></footer>` tags contains the bottom banner content.

#### Defining title, metadata and stylesheet links
Certain parameters that will need to be defined for our web-page. The parameters covered are:
* Title
* Character Encoding
* Setting Viewport
* Adding the Font Link
* Adding the Stylesheet Link

As stated in the previous section this information is to be included within the `<head></head>` tags. The final code used to define these parameters for the PawPulse index.html is:
```
  <head>
    <title>Paw Pulse</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://fonts.googleapis.com/css?family=Jua|Roboto+Mono&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="style.css">
  </head>   
```
##### Title
It is important that our web-page has a title. The title corresponds to the information that is displayed for the page in search-engine results and in the browser tab. The title will also be used to define the web-page if it is stored in bookmarks or favourites.
 
To define the title of the web-page we simply use the HTML tag `<title></title>` and insert the title information between the >< brackets. For the PawPulse website we simply set the title to "PawPulse" and hence the line of code used to do this becomes: `<title>PawPulse</title>`.

##### Character Encoding
For a web browser to successfully display a web-page it must know which character set is being used. We therefore must define the character set that is being used by the web-page.
 
The character encoding is specified in the `<meta charset="">` tag. For the PawPulse website we simply set this to utf-8 (this is already the default for HTML5, however it is still good practice to specify this). Hence the tag becomes `<meta charset="utf-8">`

##### Setting Viewport
Nowadays it is important that a web-page is designed to be viewed on differently sized monitors, including hand-held devices. We therefore must develop a website that is responsive to the viewport size. This is known as a "responsive" website. 

We initially set the viewport using the following code `<meta name="viewport" content="width=device-width, initial-scale=1.0">` 

The `meta name="viewport"` tells the browser how to control the sizing of the page.

The `content="width=device-width,` tells the browser that the width of the page should change with the width of the viewport.

The `initial-scale=1.0"` tells the browser that the initial zoom level of the page is 1.

##### Adding the Font Link
In order to use custom fonts within our web-page we must define a link to these fonts. To find custom fonts we can use [Google Fonts](https://fonts.google.com/). Here we can search through a large library of fonts and simply select the ones we would like to use. Once the fonts have been selected we can find the desired link in the "Embed" window. For the PawPulse website it was decided to use the fonts [Jua](https://fonts.google.com/specimen/Jua) and [Roboto Mono](https://fonts.google.com/specimen/Roboto+Mono). Therefore the link became `<link href="https://fonts.googleapis.com/css?family=Jua|Roboto+Mono&display=swap" rel="stylesheet">` 

##### Adding the Stylesheet Link
It is important that we link a stylesheet to the web-page so that the browser knows where to look for the CSS styling commands. To link the stylesheet we use the following format `<link rel="stylesheet" href="path of stylesheet file">`. For the PawPulse website the name of the stylesheet is simply style.css so the code becomes `<link rel="stylesheet" href="style.css">`

_It is important to note that in the case of the PawPulse website the stylesheet file is kept within the same folder as the index.html file so we can link by simply using "style.css". If files are kept in separate folders then the full file path will have to be used. It is therefore good practice to keep all website files within the same folder._

#### Creating a top navigational menu
Now that we have some basic parameters defined for our web-page let's start to add some content. Firstly lets add a top navigational menu so that users can navigate to other web-pages from the index.html. The navigational menu used within the PawPulse index.html has an image followed by three links hence this section will cover:
* Adding images using HTML
* Lists
* Links

As stated in the Starting the HTML Document section this information is to be included within the `<header></header>` tags. The final code used to create the top navigational menu for the PawPulse index.html is: 

```
  <header>
    <img src="img\logo.png" alt="pawpulse logo" class="header-logo">
    <nav>
      <ul>
        <li><a href="index.html">Home</a></li>
	<li><a href="liveData.html">Live Data</a></li>
	<li><a href="https://github.com/jimmyng94/PawPulse">Github</a></li>
      </ul>
    </nav> 
  </header>   
``` 

##### Adding images using HTML
The first line of the code above inserts an image into our web-page. Images can be added into a web-page in various ways, either by using HTML or CSS. To add an image using HTML we use the `<img>` tag. This tag requires two attributes:

`src` this specifies the file path used to link the image to the web-page.

`alt` this specifies the alternate text for an image.

For the PawPulse index.html page the image we would like to use is called "logo.png" and is stored in a folder called "img" within the website folder. Therefore, the file path becomes `img\logo.png`. For the alternate text we simply used a description of the image hence this becomes `pawpulse logo`. Finally we add an extra attribute the `class` attribute. This simply assigns a class to the image and will allow us to assign styling commands using CSS. For the PawPulse index.html we assigned this class as `header-logo`. Adding all this information together the line of code becomes: `<img src="img\logo.png" alt="pawpulse logo" class="header-logo">`.

##### Lists
The easiest way to create a menu is to use the list format. Here we use an "unordered list". To build an unordered list we must use two sets of tags the `<ul>` tag and the `<li>` tag, where:

`<ul>` defines that an unordered list is being used.

`<li>` defines a list element.

For the PawPulse index.html web-page the list contains three elements "Home", "Live Data", and "Github". Therefore the code to build this list becomes:
```
<ul>
  <li>Home</li>
  <li>Live Data</li>
  <li>Github</li>
</ul>
```
##### Links
To turn a list into a navigational menu links must be added. To add a link use the HTML hyperlink tag `<a>`. This tag requires one attribute `href` which defines the path that should be taken to reach the required web-page. As a large block of links is being defined a `<nav>` tag is used. This tag effectively groups the links and give the browser extra information. Using this tag will also make it easier to style the list when using CSS. Adding these tags and the corresponding attributes to the list code the navigational menu is built. The code becomes:
```
<nav>
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="liveData.html">Live Data</a></li>
    <li><a href="https://github.com/jimmyng94/PawPulse">Github</a></li>
  </ul>
</nav>
```
_Where "Home" and "Live Data" are linked to files within the website folder and "Github" is linked to an external web-page._
 
#### Creating the main content
For the PawPulse index.html page only text-based content is used. This section will highlight how this was done. The main points covered in this section are:
* Sections
* Text Types

As stated in the "Starting the HTML Document" section this information is to be included within the `<main></main>` tags. The final code used to create the main content for the PawPulse index.html is:

```
<main>
  <section class="title-banner">
    <h1>PawPulse is an opensource community focused on developing non-invasive health monitoring systems for pets</h1>
  </section>
			
  <section class="index-banner1">
    <h2>Motivation</h2>
    <p>As a community of animal lovers we aim to help increase overall understanding of pet wellbeing and grant owners the ability to monitor their pet's health through opensource designs.</p>
  </section>
			
  <section class="title-banner">
    <h1>Current Project: Steps & Heartrate Monitor</h1>
  </section>
			
  <section class="index-banner2">
    <h2>Approach</h2>
      <p>Our approach is to develop projects for educational purposes rather than profitability. All our designs are opensource which allows the community to actively participate in the development process.</p>
  </section>
</main>
```

##### Sections
The content is split into several sections. This is useful for many reasons and necessary for styling each section individually. In order to split content into sections the `<section>` tag is used. Each section is defined with a class attribute so that it can be referred to when styling. In the PawPulse index.html there are three different sections: `title-banner`, `index-banner1`, and `index-banner2`. The code to build these sections becomes:
``` 
<section class="title-banner"></section>

<section class="index-banner1"></section>

<section class="title-banner"></section>

<section class="index-banner2"></section>
```

_The HTML div tag is also commonly used for defining groups of content, however, the div tag does not carry any information regarding the content as it is a non-semantic element (section is a semantic element). If we know that the content we are defining is to be a section then it is good practice to use the section tag instead of div._

##### Text Types
In HTML there are various text types, a selection of which are given below:
```
<h1>
<h2>
<p>
```
`<h1>` heading 1 text.

`<h2>` heading 2 text.

`<p>` paragraph text.

In the PawPulse index.html `<h1>` is used for text corresponding to the "title-banner" section, `<h2>` for titles within sections "index-banner1" and "index-banner2", and `<p>` for main text within sections "index-banner1" and "index-banner2". Therefore the code becomes:
```
<section class="title-banner">
  <h1>Title banner text</h1>
</section>
			
<section class="index-banner1">
  <h2>Section title</h2>
  <p>Main text</p>
</section>
			
<section class="title-banner">
  <h1>Title banner text</h1>
</section>
			
<section class="index-banner2">
  <h2>Section title</h2>
  <p>Main text</p>
</section>
```
By filling in the desired text at each point the code given previously is reached. 

#### Creating a bottom banner
Finally we would like to add a bottom banner to our web-page. This can hold information such as contact details, licenses, disclaimers, social media links, and a navigational menu. This section will only cover content types used in the bottom banner of the PawPulse index.html page. These are:
* Contact Details
* Licenses
* Social Media Links

As stated in the "Starting the HTML Document" section this information is to be included within the `<footer></footer>` tags. The final code used to create the bottom banner for the PawPulse index.html is:
```
<footer>
  <ul>
    <li><h1>Contact us:<h1></li>
    <li><h1>pawbeatstudent@gmail.com<h1></li>
    <div class="footer-license"><li><h2>MIT License Copyright (c) 2020 PawPulse</h2></li></div>
  </ul>
			
  <div class="footer-social">
    <a href="https://www.instagram.com/paw_pulse/"><img src="img\instagram.png" alt="instagram logo"></a>
    <a href="https://twitter.com/paw_pulse"><img src="img\twitter.png" alt="twitter logo"></a>
    <a href="https://github.com/jimmyng94/PawPulse"><img src="img\github.png" alt="github logo"></a>
  </div>
</footer>
````
##### Contact Details
To include the contact information an unordered list is used. As "Contact us:" and "pawbeatstudent@gmail.com" are on different lines, each get a separate list element. The text type `<h1>` is used here. The code in the footer becomes:
```
<ul>
  <li><h1>Contact us:<h1></li>
  <li><h1>pawbeatstudent@gmail.com<h1></li>
</ul>    
```

##### Licenses 
There are many open-source licenses that you can choose from for your website and software. A list and description of these licenses can be found at https://opensource.org/licenses. For PawPulse we use the [GNU v3.0](https://github.com/jimmyng94/PawPulse/blob/master/LICENSE) license. 

For the PawPulse index.html the license is added into the list with the contact information. A `<div>` tag, `class` attribute, and `<h2>` text type are added to this line to allow further styling options. The code therefore becomes:
```
<ul>
  <li><h1>Contact us:<h1></li>
  <li><h1>pawbeatstudent@gmail.com<h1></li>
  <div class="footer-license"><li><h2>GNU v3.0 License Copyright (c) 2020 PawPulse</h2></li></div>
</ul>    
```

##### Social Media 
Separate PawPulse links are created for Instagram, Twitter, and Github. Links to these accounts are defined using images. To do this the `<a>` tag and the `<img>` are used. Again a `<nav>` tag is used to group these links. The code for these image links becomes:
```
<nav class="footer-social">
    <a href="https://www.instagram.com/paw_pulse/"><img src="img\instagram.png" alt="instagram logo"></a>
    <a href="https://twitter.com/paw_pulse"><img src="img\twitter.png" alt="twitter logo"></a>
    <a href="https://github.com/jimmyng94/PawPulse"><img src="img\github.png" alt="github logo"></a>
</nav>
```

## Live Data File (liveData.html)
### Description
The Live Data file is where the data from the PawPulse hardware is presented. This file uses HTML as well as JavaScript to complete this objective. The file utilises the PubNub API to receive data in real-time and then plots the data using the EON graphing library. How the web-page uses these libraries will be explained below.

### JavaScript Code
This section will explain the required JavaScript elements of code used in the Live Data file for PubNub and EON.

#### PubNub
##### Installing PubNub
In order to use the PubNub library the library must first be installed. This is done by including the following code:
```
<script src="https://cdn.pubnub.com/sdk/javascript/pubnub.4.20.2.js"></script>
```

##### Creating a PubNub Instance
Like the PawPulse web client program an instance of PubNub must be created before interactions with the required channel can be undertaken. To do this in JavaScript the following code can be used:
```
  var pubnub = new PubNub({
  publishKey: "publish key",
  subscribeKey: "subscribe key",
  ssl: true
  });
```
where the publish and subscribe key relate to the PawPulse keys. These keys must match those being used by the PawPulse web client program.

##### Adding a Listener
To define what is done with the data received from the PubNub channel a listener must be created. To create a listener the PubNub addListener() function can be used. Within this function different variables can be defined in order to store message information. Within the PawPulse website two variables are defined, one to store the actual message data and the other to store the channel data. If-statements are then used to sort the data by channel and display each message in the correct place using the getElementbyID() function. Using this function the number associated within the JSON message can be extracted from the data. The code to do all of this is:
```
pubnub.addListener({ 
  message: function(m) {  
    var msg = m.message;
    var channelName = m.channel;
    console.log(m.message); 
    if (channelName == "bpm") {
      document.getElementById("bpmMsg").innerHTML = msg.eon.bpm;
    }
    if (channelName == "step") {			 
      document.getElementById("stepMsg").innerHTML=msg.eon.steps;
    }
  }
});
```  

##### Subscribing
Before the Listener is able to locate the message data it must first know what channels to listen on. To do this the PubNub subscribe() function is used. This function can be used to subscribe to as many channels as needed. In this case they relate to the channels set in the PawPulse web client program. These are bpm and step. The code used to subscribe becomes:
```
pubnub.subscribe({ 
  channels: ['bpm','step'] 
});
```

#### EON
##### Installing EON
In order to use the EON library the library must first be installed. This is done by including the following code:
```
<script src="https://pubnub.github.io/eon/v/eon/1.0.0/eon.js"></script>
<link rel="stylesheet" href="https://pubnub.github.io/eon/v/eon/1.0.0/eon.css"/>
```

##### Bpm Chart
To display the bpm in a graphical way a chart must be built. This is a fairly straightforward process when using EON. To do this the EON chart() function is used. The chart function takes a wide range of parameters. The parameters used for the PawPulse bpm chart are: 
* channels - defines what channel the data is on 
* history - defines if historical data is to be used 
* flow - defines if chart should flow 
* limit - defines the maximum number of data points to display 

Next the chart is generated using the generate parameter. This parameter can take many arguments. The arguments used for the PawPulse bpm chart are:
* bindto - binds to div tag
* data - defines data label and colour
* axis - defines axis label and format

By filling in the required values to code to build the chart becomes:
```
eon.chart({
  pubnub: pubnub,
  channels: ["bpm"],
  history: false,
  flow: true,
  limit: 5,
  generate: {
    bindto: '#heartrateChart',
    data: {
      colors: {"bpm": "red"},
      labels: true
    },
    axis: {
      x: {
	label: "TIME",
	tick: { format: "%b%d-%H:%M:%S" }
      },
      y: {
	label: "BPM"
      },
    }
  }
});
``` 

##### Steps Chart
To display the step count in a graphical way a chart must be built. This is done in the same way as the bpm chart. The chart function takes a wide range of parameters. The parameters used for the PawPulse step count chart are: 
* channels - defines what channel the data is on 
* history - defines if historical data is to be used 
* flow - defines if chart should flow 
* limit - defines the maximum number of data points to display 

Next the chart is generated using the generate parameter. This parameter can take many arguments. The arguments used for the PawPulse step count chart are:
* bindto - binds to div tag
* data - defines data label and colour
* axis - defines axis label and format

By filling in the required values to code to build the chart becomes:
```
eon.chart({
  pubnub: pubnub,
  channels: ["step"],
  history: false,
  flow: true,
  limit: 10,
  generate: {
    bindto: '#stepCountChart',
    data: {
      colors: {"steps": "blue"},
      labels: true
    },
    axis: {
      x: {
        label: "TIME",
	tick: { format: "%b%d-%H:%M:%S" }
      },
      y: {
	label: "STEP COUNT"
      },
    }
  }
});
``` 

## Style File (style.css)
### Description
The Style file contains all the CSS code used for styling both the Index file and the Live Data file. This file defines all the website styling from position and size of background images to the size and font style of text. This file is solely written using the CSS language. 
### CSS Code
CSS is a huge language with countless styling commands. This section will explain the very basics of some CSS elements used in the Style file code. Many full CSS guides can be found online.

#### Styling
##### Reset stylesheet
In order to make sure that no browser specific default styling may affect the styling of the website it is good practice to reset the stylesheet. A full stylesheet reset is available [here](http://html5doctor.com/html-5-reset-stylesheet/). This has been included at the beginning of the style.css file.

##### Defining what to Style
In order to style any class, section, text type, etc we must somehow let the CSS document know which object we are referring to. To do this simply use the . command. An example of this is given below:
```
.index-banner1 {*style command*}
``` 

##### Position and Sizing
CSS has countless ways in which an object can be positioned or sized. Here we will only cover the basic commands:
* width - sets the width of the object
* height - sets the height of the object
* margin - sets the margin of the object
* padding - sets the padding of the object

Commands like these can be used in combinations to correctly size or position the object as required.

##### Fonts
CSS can also be used to define certain fonts that have been included in the HTML files. A list of basic font commands is given below:
* font-family - sets font type
* font-weight - sets the weight of the font
* font-size - sets the font size
* color - sets the color
* text-shadow - sets the size of shadow
* text-align - aligns the text on the page

##### Responsiveness 
CSS can be used for creating responsive websites. To do this the "@media only screen and (min-width:) {}" function can be used. This function defines a minimum width that all the command in the curly brackets should be implemented after. It is therefore often best practice to initially design all the styling for a small viewport size i.e hand-held devices and then use this function to change the layout as the viewport increases. An example of how to use this function is given below:
```
@media only screen and (min-width: 1000px) {
  .index-banner1 h2 {
    padding: 15px;
    font-family: 'Jua', sans-serif;
    font-size: 64px;
    color: #fff;
    text-shadow: 4px 4px 8px #1e1e1e;
    text-align: center;
  }
}
```