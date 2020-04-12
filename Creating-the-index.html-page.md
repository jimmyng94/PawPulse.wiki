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

Congratulations! You have successfully created a web-page. By opening the file with a web browser you can view the page that has been created. As the page has no content you will be looking at a plain white screen. This is not a very good web-page so lets make it more interesting by adding some content. However before we do this it is important that we define some parameters associated with the web-page. This is discussed in the next section.   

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

## Title
It is important that our web-page has a title. The title corresponds to the information that is displayed for the page in search-engine results and in the browser tab. The title will also be used to define the web-page if it is stored in bookmarks or favourites.
 
To define the title of the web-page we simply use the HTML tag `<title></title>` and insert the title information between. For the PawPulse website we simply set the title to "PawPulse" and hence the line of code used to do this becomes: `<title>PawPulse</title>`.

## Character Encoding
For a web browser to successfully display a web-page it must know which character set is being used. We therefore must define the character set that is being used by the web-page.
 
To specify the character encoding use the `<meta charset="">` tag. For the PawPulse website we simply set this to utf-8 (this is already the default for HTML5, however it is still good practice to specify this). Hence the tag becomes `<meta charset="utf-8">`

## Setting Viewport
Nowadays it is important that the web-page we design can be viewed on differently sized monitors including hand-held devices. We therefore must develop a website that is responsive to the viewport size. This is known as a "responsive" website. Responsive website design is a large topic so we will only cover the basics in this guide. What is important to note is that we initially design the web-page for small hand-held devices and then as the viewport size is increased we can adjust the layout. Further information on this will be given during the styling section available here. For now all we need to do is initially set the viewport. 

We initially set the viewport using the following code `<meta name="viewport" content="width=device-width, initial-scale=1.0">` 

The `meta name="viewport"` tells the browser how to control the sizing of the page.

The `content="width=device-width,` tells the browser that the width of the page should change with the width of the viewport.

The `initial-scale=1.0"` tells the browser that the initial zoom level of the page is 1.

## Adding the Font Link
In order to use custom fonts within our web-page we must define a link to these fonts. To find custom fonts we can use [Google Fonts](https://fonts.google.com/). Here we can search through a large library of fonts and simply select the ones we would like to use. Once the fonts have been selected we can find the desired link in the "Embed" window.

For the PawPulse website it was decided to use the fonts "Jua" and "Roboto Mono". Therefore the link became `<link href="https://fonts.googleapis.com/css?family=Jua|Roboto+Mono&display=swap" rel="stylesheet">` 

## Adding the Stylesheet Link
It is important that we link a stylesheet to web-page, this is so that the browser knows where to look for the CSS styling commands. As we have not created a stylesheet this link will not add any styling to our page, however, lets include one so that we do not forget later on. Styling is something that will be discussed later and a guide on this can be found here.

To link the stylesheet we use the following format `<link rel="stylesheet" href="path of stylesheet file">`. For the PawPulse website the name of the stylesheet is simply style.css so the code becomes `<link rel="stylesheet" href="style.css">`

_It is important to note that in the case of the PawPulse website the stylesheet file is kept within the same folder as the index.html file therefore we can link by simply using "style.css". If files are kept in separate folders then the full file path will have to be used. It is therefore good practice to keep all website files within the same folder._ 

# Creating a top navigational menu

# Creating the main content

# Creating a bottom banner