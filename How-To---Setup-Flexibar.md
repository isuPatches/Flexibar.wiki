### Step 1 - Setup a navigation page

This is just recursive un-ordered lists with links to other pages.  The id's on the ```<li>``` items are very important for highlighting the user's location and they'll come into play later.

```html
<ul>
    <li id="home">
        <a href="/" title="Home">Home</a>
    </li><li id="category1">
        <a href="#" title="Category 1">Category 1</a>
        <ul>
            <li id="page1"><a href="/pages/page1.php" title="Page 1">Page 1</a></li>
            <li id="page2"><a href="/pages/page2.php" title="Page 2">Page 2</a></li>
            <li id="page3"><a href="/pages/page3.php" title="Page 3">Page 3</a></li>
        </ul>
    </li><li id="category2">
        <a href="#" title="Category 2">Category 2</a>
        <ul>
            <li id="page4"><a href="/pages/page4.php" title="Page 4">Page 4</a></li>
            <li id="page5"><a href="/pages/page5.php" title="Page 5">Page 5</a></li>
        </ul>
    </li>
</ul>
```

**NOTE**  The end and start elements must be back to back like: ```</li><li id="category1">```  This is not by mistake...some browsers will add additional pixels and space if they aren't.

### Step 2 - Adding the CSS to your pages

Unfortunately IE7 sucks...so yea...there are two stylesheets :(

```html
<link rel="stylesheet" href="/css/flexi-bar.css" type="text/css" media="screen"/>

<!--[if IE 7]>
    <link rel="stylesheet" href="/css/flexi-bar-IE7-adjustments.css" type="text/css" media="screen"/>
<![endif]-->
```

### Step 3 - Adding flexi-bar and highlighting the user's location

This is just a simple include with PHP and some JavaScript to alter the CSS class for the id you want to highlight.

```html
<div id="flexi-bar">
    <?php include("../inc/flexi-bar.php"); ?>
    <script type="text/javascript">
        document.getElementById("category1").className  = "current";
        document.getElementById("page2").className  = "current";
    </script>
</div>
```