# Introduction
On this page you can find a guide on how the real-time aspect of the **liveData.html** page for the **PawPulse** website was created. This was done by utilising the PubNub API. Although this guide is tailored towards the **PawPulse** website the guide is written in a way that will teach the user the basics of working with real-time data and how to display it using PubNub. To follow along with this guide a text editor, web browser, and PubNub account is required. The full liveData.html code can be found [here](https://github.com/jimmyng94/PawPulse/blob/master/website/liveData.html)   

# Table of Contents
* [Introduction to JavaScript scripting](#Introduction-to-PHP-scripting)
* [Using PubNub](#Using-PubNub)
* [Using Eon](#Using-EON)

# Introduction to JavaScript scripting
In the last [guide](https://github.com/jimmyng94/PawPulse/wiki/Creating-a-HTML-web-page) I walked you through how to create a basic web-page using HTML. HTML is useful for defining static content within a website, however, if we require the website to offer any dynamic capabilities such user or data interaction we will need to use JavaScript. JavaScript is used all across the internet. Teaching materials from basic guides to advanced video tutorials can be easily found relating to this topic, so, rather than reinventing the wheel this guide will only cover JavaScript associated with the use of the PubNub API and EON.

To include JavaScript within our HTML document we will need to make use of the `<script>` tag. This tag tells the browser that the following code is written in JavaScript. We can also link the script tag to other script files using the `src` attribute. This will allow us to use the custom JavaScript functions supplied by PubNub and EON. 

# Using PubNub
This section will introduce you to the PubNub API and hopefully teach you how it can be used within our web-page for receiving real-time data. This section will cover the following topics:
* [Introduction to the PubNub API](#Introduction-to-the-PubNub-API)
* Installing PubNub
* Instantiating PubNub
* Subscribe and Publish
* Testing using the PubNub console

### Introduction to the PubNub API
The PubNub API is a free API that can be used for applications. In order to use this API within your application you must sign up for an account, this can be done at https://www.pubnub.com/. The PubNub API works by using keys and channels. Each application is designated a set of keys.

### Installing PubNub

### Instantiating PubNub

### Subscribe and Publish

# Using EON
