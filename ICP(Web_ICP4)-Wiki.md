## Overview
Introduction into object-oriented JavaScript and jQuery

## Task 1 (Hover Image)
### For task 1, Use JavaScript to complete the task
* When the user mouse hovers over an image, it should change the empty frame with the relevant images and text.

## Task 2 (Github User Finder)
### For task 2, Create a web page that allows the user to search for a GitHub user
* Displays the following user's account details
  * Name
  * ID
  * Profile picture
  * Link to the user's account
* Extra: Add any additional details or design page.

## GitHub Repository
* [https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP4](https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP4)

## Screenshot
### Task 1
<img src="https://i.imgur.com/xhzuoZw.png" width="75%">
<img src="https://i.imgur.com/PV9fG1d.png" width="75%">

### Code Snippets
* https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP4/Source/Task%201
* Javascript code
```
function upDate(previewPic) {
    const images = previewPic.getAttribute( "src" );
    const words = previewPic.getAttribute( "alt" );
    document.getElementById('image').style.backgroundImage="url('" + images + "')";
    document.getElementById('image').innerHTML=words;
}

function unDo() {
    document.getElementById('image').innerText= "Hover over an image below to display here.";
    document.getElementById('image').style.background='peachpuff';
}
```

### Task 2
<img src="https://i.imgur.com/LUSdhyH.png" width="75%">
<img src="https://i.imgur.com/74DsZSe.png" width="75%">
<img src="https://i.imgur.com/MwROJsf.png" width="75%">

### Code Snippets
* https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP4/Source/Task%202