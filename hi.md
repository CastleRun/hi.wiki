# hi
> I don't have a very good graphics card, so 3D games tend to lag a lot.  Therefore, I have created hi.

> –CastleRun, creator of hi

## Information
### Hi
![](http://fakeurl.url/fake.jpg)
* **Type**: Graphics
* **Programming Languages**: Javascript
* **Main Developer**:CastleRun
* **First release**:[0.0 Alpha(December 7,2015)](https://github.com/CastleRun/hi/wiki/Nonworking-Versions)
* **Latest Release**:0.4 Alpha(December 26, 2015)
* **Languages**:N/A
* **Website**:N/A

## Setup

1. Create a `canvas` element on your webpage and make sure to give it an `id`.  This is where you will render your graphics
```html
<canvas id="3d" width="200" height="100>Please use a newer browser</canvas>
```
2. Put the hi library on your website.
3. Reference the files in a script tag on your webpage, like:
```html
<script src="this/is/a/path/hi/a.js></script>
```
4. Create another `script` element a with what you want to do with your canvas.  Put it last in your `body` tag.
```html
<script>
      var c=document.getElementById("3d");
      var ctx=c.getContext("2d");
      line(ctx,1,1,1,-1,1,1);
      line(ctx,1,1,2,-1,1,2);
    </script>
```
5. Load the page and you're done!