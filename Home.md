<html>
    <head>
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <meta charset="UTF-8" />
        <link href="https://github.com/bgdos/progress/blob/gh-pages/css/style-index.css" rel="stylesheet">
        <script src="https://github.com/bgdos/progress/blob/master/js/jquery.min.js"></script>
    </head>
    <body>
        <header>
            <div class="menu"><img src="https://cdn4.iconfinder.com/data/icons/basic-ui-elements/700/06_menu_grid-512.png"></div><a>JS = Juan Salgado_</a>
        </header>
        <container>
            <div>
                <h1>Welcome to my page!</h1>
                <article><p>I want to help other people with my creations or improvements.</p><img src="http://assets.webspeaks.in/content/uploads/2015/01/html5_css3_javascript.png"></article>
            </div>
            <div>
                <h2>Multiple Progress bars</h2>
                <article>
                    <p>1.- What we have here is a modified version of IVAN LAZAREVIC, you can access the original source <a href="http://workshop.rs/2012/12/animated-progress-bar-in-4-lines-of-jquery/">here. </a> I just take the first part (html structure and css for the div), and modified the JS part.</p>
                    <iframe src="http://workshop.rs/2012/12/animated-progress-bar-in-4-lines-of-jquery/"></iframe>
                    <p>2.- Now lets get started, first of all the HTML, I just made a table to add multiple progress bars...</p>
                    <iframe src="http://www.codeshare.io/as7J9"></iframe>
                    <p>3.- Now the css, I made 4 styles to change the progress bar color accoding to its value:
                        <ol>
                            <li>0 to 25. <span class="red">Red color</span></li>
                            <li>26 to 50. <span class="orange">Organge color</span></li>
                            <li>51 to 75. <span class="green">Green color</span></li>
                            <li>75 to 100. <span class="blue">Blue color</span></li>
                        </ol>
                    </p>
                    <iframe src="http://www.codeshare.io/jBKK9"></iframe>
                    <p>4.- Adding some animation...</p>
                    <iframe src="http://www.codeshare.io/jlVE9"></iframe>
                    <p>5.- Lets work on the JS part.
                        <ol>
                            <li>Lets made an array with the values.</li>
                            <li>We need a cicle to get all the div's with the id 'progress' and a div child</li>
                            <li>Optionally, We can add a class to the div, so we can change the value later.</li>
                            <li>Finally we made the call of the progress function sending the value and a parent div</li>
                        </ol>
                    </p>
                    <iframe class="js" src="http://www.codeshare.io/wsnBs"></iframe>
                    <p>5.- The progress JS, I modified the original JS to add some criteria so we can add the desire color for the value of our progress bar according to the step # 3</p>
                    <iframe src="http://www.codeshare.io/iaNz0"></iframe>
                    <p>6.- The final result...</p>
                    <iframe class="demo" src="http://bgdos.github.io/progress/demo-1.html"></iframe>
                    <p>7.- With a image instead of the bg color</p>
                    <iframe class="demo2" src="http://bgdos.github.io/progress/demo-2.html"></iframe>
                </article>
            </div>
            <div class="footer">
                <h3>Juan Salgado Github repo: </h3><a href="https://github.com/bgdos/progress"><img src="http://www.saadmir.com/github.png"></a>
            </div>
        </container>
    </body>
</html>