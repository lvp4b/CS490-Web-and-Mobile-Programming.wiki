# Overview

An introduction to HTML and CSS

## Task 1 (HTML)
* Create an HTML file

* In this HTML file, we will implement:
   * paragraphs 
   * heading
   * unordered list
   * ordered list
   * two or more div and span elements 
   * at least four block and inline elements 
   * clickable images with redirect links, and videos

## Task 2 (Google page)
* Using source code provided by course
* Add notification icon and image to the top right corner of the page
* Add recently open tabs below google search bar

## Task 3 (cube-shaped color grid)
* Create a cube-shaped color grid using div, span, and css elements
   * Individual cube should be 70 x 70
   * Cube should be center-aligned

## Github Repository
* https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP2

## Screen Shots

### Task 1
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP2/Documentation/Index%20file.png?raw=true" width=75% height=75%>
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP2/Documentation/Web%20page.png?raw=true" width=75% height=75%>

### Code Snippets
https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP2/Source/Task%201

## Task 2
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP2/Documentation/Google%20page%20Webstorm.png?raw=true" width=75% height=75%>
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP2/Documentation/Google%20page.png?raw=true" width=75% height=75%>

## Code Snippets

https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP2/Source/Task%202

```
    <section class="cards">
      <a class="card" href="https://www.github.com/">
        <img src="https://github.githubassets.com/favicons/favicon.svg">
        GitHub
      </a>
      <a class="card" href="https://www.imgur.com/">
        <img src="https://s.imgur.com/images/favicon-96x96.png">
        Imgur
      </a>
      <a class="card" href="https://www.slack.com/">
        <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAAzFBMVEVKFEyScpNLFU1cK16Mao1hMmOEX4WObZBWJFiQb5FZKFtNGE97VH1QHFJOGVBsQW5jNWV2TXdsQG1aKVxdLV9WI1dwRXGObI9pPGpTIFVPG1FfL2FSH1RVIld8VX1YJlpOGlBbK12RcZJMFk5iNGSBW4JmOGhgMGF3TniLaIx9Vn5lN2eFYYaNa45eLmB5UXtkN2ZUIVaGYodkNmVtQm9YJ1pRHVOHZImCXIN1THZgMWKDXoR9V392TniMaY1nOmmKZ4tpPWtXJVlvRHFqMc1IAAABCklEQVR4Xr3RxZLEIBSG0f9C3NPuPu7u/v7vNEE6dFdRM7s+i0sFvg0EO9X0/CQFeqfeCWwyh4gmCKgSwGJOlRCuWG5gMSKBrcTch03jvwD9Z9eFNcj4gcRj1EE2H5n7OaS93+lA7uXQPKo96kDt9aH4JnDUNS+xEEsLSmKCC0zFMoWY3RmUdBKSFCYDoHPmNCCCaw6DSTC2v8bnw+E9llHrCkBUHkvJbbz1hC4Tl+khWtDaHrQjGXAxH1CSEWwGzUJMH09ktKHkRPTCdBCEdfCKteItj6EDjDuHUvnBsKkO7EywIvr8+juofMNCnnTVUsCird6Gq99o80PkRFh6VcZgFafyYDDDbv0CWLgS6JWTyyIAAAAASUVORK5CYII=">
        Slack
      </a>
      <a class="card" href="https://www.wikipedia.org/">
        <img src="https://en.wikipedia.org/static/favicon/wikipedia.ico">
        Wikipedia
      </a>
      <a class="card" href="https://www.google.com/gmail">
        <img src="https://www.gstatic.com/images/branding/product/2x/gmail_32dp.png">
        GMail
      </a>
      <a class="card" href="https://www.youtube.com/">
        <img src="https://www.youtube.com/s/desktop/ebcf1b0f/img/favicon_96.png">
        YouTube
      </a>
    </section>
```

### Task 3
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP2/Documentation/Cube%20Grid.png?raw=true" width=75% height=75%>
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP2/Documentation/Index%20file.png?raw=true" width=75% height=75%>

### Code Snippets
https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP2/Source/Task%203

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Cubes</title>
    <style>
        body {
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0;
            height: 100vh;
        }

        .cubes {
            display: grid;
            grid-template-columns: repeat(3, 70px);
            grid-template-rows: repeat(3, 70px);
            column-gap: 10px;
            row-gap: 10px;
        }
    </style>
</head>
<body>
    <div class="cubes">
        <span style="background: #6f8c50"></span>
        <span style="background: #b05c0f"></span>
        <span style="background: #3dea49"></span>
        <span style="background: #361487"></span>
        <span style="background: #eed5dc"></span>
        <span style="background: #dfb93c"></span>
        <span style="background: #e03769"></span>
        <span style="background: #2eb9fb"></span>
        <span style="background: #d13617"></span>
    </div>
</body>
</html>
```

## References

* Task 2 code provided by course