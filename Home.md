<html>
    <head>
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <meta charset="UTF-8" />
    </head>
    <body>
        <container>
            <div>
                <h2>Multiple Progress bars</h2>
                <article>
                    <p>1.- What we have here is a modified version of IVAN LAZAREVIC, you can access the original source <a href="http://workshop.rs/2012/12/animated-progress-bar-in-4-lines-of-jquery/">here. </a> I just take the first part (html structure and css for the div), and modified the JS part.</p>
                    <iframe src="http://workshop.rs/2012/12/animated-progress-bar-in-4-lines-of-jquery/"></iframe>
                    <p>2.- Now lets get started, first of all the HTML, I just made a table to add multiple progress bars...</p>
```html
<table  class="prod-status" onload="progress()">
    <thead>
      <tr>
          <th>Progress</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><div id="progress"><div></div></div>
        </td>
      </tr>
      <tr>
        <td><div id="progress"><div></div></div>
        </td>
      </tr>
      <tr>
        <td><div id="progress"><div></div></div>
        </td>
      </tr>
      <tr>
        <td><div id="progress"><div></div></div>
        </td>
      </tr>
      <tr>
        <td><div id="progress"><div></div></div>
        </td>
      </tr>
      <tr>
        <td><div id="progress"><div></div></div>
        </td>
      </tr>
      <tr>
        <td><div id="progress"><div></div></div>
        </td>
      </tr>
   </tbody>
</table>
```

<p>3.- Now the css, I made 4 styles to change the progress bar color accoding to its value:
                        <ol>
                            <li>0 to 25. <span class="red">Red color</span></li>
                            <li>26 to 50. <span class="orange">Organge color</span></li>
                            <li>51 to 75. <span class="green">Green color</span></li>
                            <li>75 to 100. <span class="blue">Blue color</span></li>
                        </ol>
                    </p>
```css
/* progress bar */
/* default value 76 to 100 */
.progress{
  -webkit-animation: progress 1s linear infinite;
	-moz-animation: progress 1s linear infinite;
	animation: progress 1s linear infinite;
	background-repeat: repeat-x;
	background-size: 30px 30px;
	background-image: -webkit-linear-gradient(-45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
	background-image: linear-gradient(-45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
    background-color: CornflowerBlue;
	box-shadow:inset 0px 0px 6px 2px rgba(255,255,255,.3);
}
/* value 0 to 25 */
.progress-min{
    -webkit-animation: progress 1s linear infinite;
	-moz-animation: progress 1s linear infinite;
	animation: progress 1s linear infinite;
	background-repeat: repeat-x;
	background-size: 30px 30px;
	background-image: -webkit-linear-gradient(-45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
	background-image: linear-gradient(-45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
    background-color: #d43535;
	box-shadow:inset 0px 0px 6px 2px rgba(255,255,255,.3);
}
/* value 26 to 50 */
.progress-mid{
    -webkit-animation: progress 1s linear infinite;
	-moz-animation: progress 1s linear infinite;
	animation: progress 1s linear infinite;
	background-repeat: repeat-x;
	background-size: 30px 30px;
	background-image: -webkit-linear-gradient(-45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
	background-image: linear-gradient(-45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
    background-color: #ea8209;
	box-shadow:inset 0px 0px 6px 2px rgba(255,255,255,.3);
}
/* value 51 to 75*/
.progress-average{
    -webkit-animation: progress 1s linear infinite;
	-moz-animation: progress 1s linear infinite;
	animation: progress 1s linear infinite;
	background-repeat: repeat-x;
	background-size: 30px 30px;
	background-image: -webkit-linear-gradient(-45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
	background-image: linear-gradient(-45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
    background-color: #00cb08;
	box-shadow:inset 0px 0px 6px 2px rgba(255,255,255,.3);
}
```
<p>4.- Adding some animation...</p>
```css
@-webkit-keyframes progress
{
to {background-position: 30px 0;}
}
@-moz-keyframes progress
{
to {background-position: 30px 0;}
}

@keyframes progress
{
to {background-position: 30px 0;}
}

/* Propiedades animacion y keyframes */
@-webkit-keyframes move {
	0% {background-position: 0px 0px, 0 0, 0 0}
	100% {background-position: -100px 0px, 0 0, 0 0}
}
```
                    <p>5.- Lets work on the JS part.
                        <ol>
                            <li>Lets made an array with the values.</li>
                            <li>We need a cicle to get all the div's with the id 'progress' and a div child</li>
                            <li>Optionally, We can add a class to the div, so we can change the value later.</li>
                            <li>Finally we made the call of the progress function sending the value and a parent div</li>
                        </ol>
                    </p>
```javascript
function progress()
{
    var values = [25, 50, 75, 90, 68, 45];
    var i = 0;
    $('#progress:first-child').each(function() { 
		$(this).find('div').addClass ="v"+i; //optional
        progressBar(values[i], $(this));
        i++;
    });
}
```
                    <p>5.- The progress JS, I modified the original JS to add some criteria so we can add the desire color for the value of our progress bar according to the step # 3</p>
```javascript
function progressBar(percent, $element) {
    var progress =  $element.find('div');
    if (percent <= 25)
        progress.addClass('progress-min');
    else if (percent <= 50 & percent > 25)
        progress.addClass('progress-mid');
    else if (percent <= 75 & percent > 50)
        progress.addClass('progress-average');
    else if(percent > 75)
        progress.addClass('progress');
	progress.animate({ width: percent + '%' }, 500).html(percent + "%&nbsp;");
}
```
                    <p>6.- The final result...</p>
                    <iframe class="demo" src="http://bgdos.github.io/progress/demo-1.html"></iframe>
                    <p>7.- With a image instead of the bg color</p>
                    <iframe class="demo2" src="http://bgdos.github.io/progress/demo-2.html"></iframe>
                </article>
            </div>
            <div class="footer">
                <h3>Juan Salgado Github repo: </h3><a href="https://github.com/bgdos/progress">Here!</a>
            </div>
        </container>
    </body>
</html>