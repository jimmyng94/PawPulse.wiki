# Introduction
On this page you can find a guide on how the **index.html** page for the **PawPulse** website was created. Although this guide is tailored towards the **PawPulse** website the guide is written in a way that will teach the user the basics of HTML web development. Hopefully this will provide the user with the knowledge necessary for designing their own HTML web-page. To follow along with this guide a text editor and web browser is required.     

# Table of Contents
* [Starting the HTML document](#Starting-the-HTML-Document)
* [Defining title, metadata and stylesheet links](#Defining-title-metadata-and-stylesheet-links)
* [Creating a top navigational menu](#Creating-a-top-navigational-menu)
* [Creating the main content](#Creating-the-main-content)
* [Creating a bottom banner](#Creating-a-bottom-banner)

# Starting the HTML document
To start the document first open up your text editor and define a standard HTML format, save the file as **index.html** in your website folder. The standard format used for the PawPulse index.html is given below:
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

By opening the file with a web browser you can view the page that has been created. As the page has no content you will be looking at a plain white screen. This is not a very good web-page so lets make it more interesting by adding some content. However before we do this it is important that we define some parameters associated with the web-page. This is discussed in the next section.   

# Defining title, metadata and stylesheet links
In this section we will look at certain parameters that will need to be defined for our web-page. This section will cover the following parameters:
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
Parameter and code description for each line of code is discussed below.

### Title
It is important that our web-page has a title. The title corresponds to the information that is displayed for the page in search-engine results and in the browser tab. The title will also be used to define the web-page if it is stored in bookmarks or favourites.
 
To define the title of the web-page we simply use the HTML tag `<title></title>` and insert the title information between. For the PawPulse website we simply set the title to "PawPulse" and hence the line of code used to do this becomes: `<title>PawPulse</title>`.

### Character Encoding
For a web browser to successfully display a web-page it must know which character set is being used. We therefore must define the character set that is being used by the web-page.
 
To specify the character encoding use the `<meta charset="">` tag. For the PawPulse website we simply set this to utf-8 (this is already the default for HTML5, however it is still good practice to specify this). Hence the tag becomes `<meta charset="utf-8">`

### Setting Viewport
Nowadays it is important that the web-page we design can be viewed on differently sized monitors including hand-held devices. We therefore must develop a website that is responsive to the viewport size. This is known as a "responsive" website. Responsive website design is a large topic so we will only cover the basics in this guide. What is important to note is that we initially design the web-page for small hand-held devices and then as the viewport size is increased we can adjust the layout. Further information on this will be given during the styling section available here. For now all we need to do is initially set the viewport. 

We initially set the viewport using the following code `<meta name="viewport" content="width=device-width, initial-scale=1.0">` 

The `meta name="viewport"` tells the browser how to control the sizing of the page.

The `content="width=device-width,` tells the browser that the width of the page should change with the width of the viewport.

The `initial-scale=1.0"` tells the browser that the initial zoom level of the page is 1.

### Adding the Font Link
In order to use custom fonts within our web-page we must define a link to these fonts. To find custom fonts we can use [Google Fonts](https://fonts.google.com/). Here we can search through a large library of fonts and simply select the ones we would like to use. Once the fonts have been selected we can find the desired link in the "Embed" window.

For the PawPulse website it was decided to use the fonts "Jua" and "Roboto Mono". Therefore the link became `<link href="https://fonts.googleapis.com/css?family=Jua|Roboto+Mono&display=swap" rel="stylesheet">` 
### Adding the Stylesheet Link
It is important that we link a stylesheet to web-page, this is so that the browser knows where to look for the CSS styling commands. As we have not created a stylesheet this link will not add any styling to our page, however, lets include one so that we do not forget later on. Styling is something that will be discussed later and a guide on this can be found here.

To link the stylesheet we use the following format `<link rel="stylesheet" href="path of stylesheet file">`. For the PawPulse website the name of the stylesheet is simply style.css so the code becomes `<link rel="stylesheet" href="style.css">`

_It is important to note that in the case of the PawPulse website the stylesheet file is kept within the same folder as the index.html file therefore we can link by simply using "style.css". If files are kept in separate folders then the full file path will have to be used. It is therefore good practice to keep all website files within the same folder._ 

# Creating a top navigational menu
Now that we have some basic parameters defined for our web-page lets start to add some content. Firstly lets add a top navigational menu so that users can navigate to other web-pages from the index.html. The navigational menu used within the PawPulse index.html has an image followed by three links hence this section will cover:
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
By adding this code into the index.html, saving, and opening the file using a web-browser, the navigational menu should be now be visible. It should look something like this:

![PawPulse Navigation Menu](https://user-images.githubusercontent.com/60410897/79117731-d2db5a00-7d83-11ea-96b5-7550d5405965.png)

### Adding images using HTML
The first line of the code above inserts an image into our web-page. Images can be added into a web-page in various ways, either by using HTML or CSS. Here we have used HTML to add our image, however, using CSS gives us more options and is especially useful for adjusting a background image. This process will be discussed within the CSS guide.

To add an image using HTML we use the `<img>` tag. This tag requires two attributes:

`src` this specifies the file path used to link the image to the web-page.

`alt` this specifies the alternate text for an image.

For the PawPulse index.html page the image we would like to use is called "logo.png" (it can be found here) and is stored in a folder called "img" within the website folder. Therefore, the file path becomes `img\logo.png`. For the alternate text we simply used a description of the image hence this becomes `pawpulse logo`. 

Finally we add an extra attribute the `class` attribute. This simply assigns a class to the image and will allow us to assign styling commands using CSS. For the PawPulse index.html we assigned this class as `header-logo`.

Adding all this information together the line of code becomes: `<img src="img\logo.png" alt="pawpulse logo" class="header-logo">`.

_There are many other attributes that can be added into the <img> tag, such as width and height, that will allow you to edit the image. I find it easier to edit the image externally by using a program like Microsoft Paint and then adjust the position of the image using CSS._  

### Lists
The easiest way to create a menu is to use the list format. Here we use something called an "unordered list". To build an unordered list we must use two sets of tags the `<ul>` tag and the `<li>` tag, where:

`<ul>` defines that an unordered list is being used.

`<li>` defines a list element.

To build the list we will open up the unordered list tag at the start of the list and close it at the end of the list. We will then encase each list element within a list element tag. For the PawPulse index.html web-page our list contains three elements "Home", "Live Data", and "Github". Therefore the code to build this list becomes:
```
<ul>
  <li>Home</li>
  <li>Live Data</li>
  <li>Github</li>
</ul>
```
### Links
Although we have created a list the list will not act as a navigational menu until we add links. To add a link we must use the HTML hyperlink tag `<a>`. This tag is used to define a hyperlink. This tag requires one attribute `href`. This attribute defines the path that should be taken to reach the required web-page. Therefore, if we are linking to an external website we would set the attribute equal to the web-address of the web-page. If we are linking to a web-page within our website folder we set the attribute equal to the file path.

As we are defining large block of links within our list we should use a `<nav>` tag. This tag effectively groups the links and give the browser extra information. Using this tag will also make it easier to style the list when using CSS.

Adding these tags and the corresponding attributes to our list code we can build a navigational menu. The code becomes:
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
 
# Creating the main content
Lets now move on to adding the main content into the web-page. The content you add into your web-page is subjective to the developer and can consist of anything from guides to marketplaces. For the PawPulse index.html page we only require text-based content so this section will highlight how to add different types of text into your web-page. The main points covered in this section are:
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

By adding this code into the index.html, saving, and opening the file using a web-browser, the main content should now be visible. The web-page should look something like this:

![PawPulse Main Content](https://user-images.githubusercontent.com/60410897/79126091-2dca7c80-7d97-11ea-8ac0-fe6cdc279183.png)

### Sections
When creating content it can be beneficial to split our content into various sections. This is useful for many reasons and necessary if we would like to style each section individually using CSS. In order to split our content into sections we use the `<section>` tag. We define each section with a class attribute so that we can refer to them when styling. If we would like more than one section to have the same styling we can simply use the same class attribute for both sections. 

In the PawPulse index.html we have four individual section with the first and third section having the same styling. Here we have created three section classes `title-banner`, `index-banner1`, and `index-banner2`. The code to build these sections becomes:
``` 
<section class="title-banner"></section>

<section class="index-banner1"></section>

<section class="title-banner"></section>

<section class="index-banner2"></section>
```

_The HTML div tag is also commonly used for defining groups of content, however, the div tag does not carry any information regarding the content as it is a non-semantic element (section is a semantic element). If we know that the content we are defining is to be a section then it is good practice to use the section tag instead of div._

### Text Types
In HTML there are various text types that we can use, a selection of these are given below:
```
<h1>
<h2>
<p>
```
`<h1>` heading 1 text.

`<h2>` heading 2 text.

`<p>` paragraph text.

The reason we use different text types in our web-page is because it gives us the ability to style each text type individually. In the PawPulse index.html we use `<h1>` for text corresponding to the "title-banner" section, `<h2>` for titles within sections "index-banner1" and "index-banner2", and `<p>` for main text within sections "index-banner1" and "index-banner2". Therefore our code becomes:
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
Now by filling in the desired text at each point we end up with the full code given previously.

# Creating a bottom banner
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
### Contact Details
It is important that you include some form of contact details within your website. This means that customers or users can get in touch with you if they are experiencing problems or giving feedback. It is also important that you are aware that the contact information you are adding to your web-page can be viewed by anyone and everyone. Hence I would advise against publishing your personal email address on your website unless you are ok with anyone having it. For the PawPulse website we set up a separate email address under pawbeatstudent@gmail.com to be used on the website.

To include the contact information we used an unordered list. As we want to have "Contact us:" and then "pawbeatstudent@gmail.com" on different lines we gave each of these a separate list element. We also give the text type for both of these lines the `<h1>` tag. Following on from the information given on lists, the code in the footer becomes:
```
<ul>
  <li><h1>Contact us:<h1></li>
  <li><h1>pawbeatstudent@gmail.com<h1></li>
</ul>    
```

### Licenses 
There are many opensource licenses that you can choose from for your website and software. A list and description of these licenses can be found at https://opensource.org/licenses. PawPulse we use the ? license. 

For the PawPulse index.html we add a line about the license that is being used into the list with the contact information. A `<div>` tag, `class` attribute, and `<h2>` text type are added to this line, to allow further styling options. The code therefore becomes:
```
<ul>
  <li><h1>Contact us:<h1></li>
  <li><h1>pawbeatstudent@gmail.com<h1></li>
  <div class="footer-license"><li><h2>MIT License Copyright (c) 2020 PawPulse</h2></li></div>
</ul>    
```

### Social Media 
It can be beneficial to have a social media presence. For PawPusle we use primarily Instagram, Twitter, and Github. In the bottom banner we specify links to these accounts using images. To do this we must combine both the `<a>` tag and the `<img>`. In order to group these links we use the `<nav>` tag. The code for these image links becomes:
```
<nav class="footer-social">
    <a href="https://www.instagram.com/paw_pulse/"><img src="img\instagram.png" alt="instagram logo"></a>
    <a href="https://twitter.com/paw_pulse"><img src="img\twitter.png" alt="twitter logo"></a>
    <a href="https://github.com/jimmyng94/PawPulse"><img src="img\github.png" alt="github logo"></a>
</nav>
```
