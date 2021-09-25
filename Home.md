# SpriteEz
A common technique to improve the performance of a web site is to use [CSS Sprites](https://www.w3schools.com/Css/css_image_sprites.asp). The idea being that all the many small image files typically used in a web site a combined into one big image, and then CSS is used to clip out the appropriate image where you want to use it. This means that the client browser does not have to load hundreds of small image files, reducing the thread load and the browser and the number of http requests and http response headers involved in the load.

This is a useful technique, however, it can be a pain to implement since you have to constantly maintain the big image and the corresponding CSS file. SpriteEz is a tool designed to make this very easy. It is incorporated directly into your Visual Studio (or other build tool) build. The user need only specify all the small image files and SpriteEz automatically generates the large PNG and the CSS file that you actually load in the web site.

Images are often needed in several states, a standard state, a grayed out state for disabled, and a highlighted state -- either to indicate selected or as a mouse hover. Generally these images need to all be generated separately. However, SpriteEz can generate the gray and the highlight image automatically from a base image. Of course if you want to manually create these derived images, you can do so, and SpriteEz will respect that too. But by default SpriteEz will generate highlight and disabled images for all those images that do not have them.

Finally, SpriteEz incorporates PNG compression optionally. This will try various algorithms on the PNG file to make it as small as possible in a lossless manner. This is an option that should be turned on only for release builds since it can be time consuming to try all the variants.

## How to use
First of all download the installer and install the software. (You can if you prefer build it directly from the source code too.)

Once there you must incorporate the SpriteEz process into your build. For example in Visual Studio:
* Right click on the properties of the web project
* Under build events under Prebuild events add the following:
```
SpriteEz.exe folder/*.png
```

This will cause the combined png file to be created out of all png files in folder. In that same folder it will create three files:
* sprite.png
* sprite.css
* sprite.html
The first file is the png combining all the others, you don't need to do much with this file except ensure that it is copied during deployment. The second is the css file giving you access to the sprite classes. Files using the sprites must have a link to this in their <head> element:

```
<link rel="stylesheet" href="~/folder/sprite.css">
```

The third file does not need to be copied. It is a convenience for the programmer. It shows all the icons and underneath gives an example of how to use that icon. You can click on the text to copy it to the clipboard.
