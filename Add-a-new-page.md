In order to add a new page, you simply have to create a new .html file, and include that inside of the navbar and you're done!

To add it to the navbar, all you have to do is add a new line inside of `index.html` and under:

    <ul class="nav navbar-nav">
Add this (substituting NAME to the name of the html file):

        <li onclick="changePage('NAME.html')"><a href="#NAME">NAME</a></li>

And you're done! The navbar exists only inside of index.html, so you don't have to add it anywhere else. The function `changePage()` handles the loading.