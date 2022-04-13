# SpriteEz
A common technique to improve the performance of a web site is to use [CSS Sprites](https://www.w3schools.com/Css/css_image_sprites.asp). The idea being that all the many small image files typically used in a web site a combined into one big image, and then CSS is used to clip out the appropriate image where you want to use it. This means that the client browser does not have to load hundreds of small image files, reducing the thread load and the browser and the number of http requests and http response headers involved in the load.

This is a useful technique, however, it can be a pain to implement since you have to constantly maintain the big image and the corresponding CSS file. SpriteEz is a tool designed to make this very easy. It is incorporated directly into your Visual Studio (or other build tool) build. The user need only specify all the small image files and SpriteEz automatically generates the large PNG and the CSS file that you actually load in the web site.

Images are often needed in several states, a standard state, a grayed out state for disabled, and a highlighted state -- either to indicate selected or as a mouse hover. Generally these images need to all be generated separately. However, SpriteEz can generate the gray and the highlight image automatically from a base image. Of course if you want to manually create these derived images, you can do so, and SpriteEz will respect that too. But by default SpriteEz will generate highlight and disabled images for all those images that do not have them.

SpriteEz also adds a new feature where you can generate different sprites for different form factors. So, for example, you can automatically resize images for smaller screens based on very large images. These are then configured in such a way that the smaller screen web page will only pull the resized images and thus reduce the size of the mages pulled in. This technique is explained in the section on Autoresizeable Images.

Finally, SpriteEz incorporates PNG compression optionally. This will try various algorithms on the PNG file to make it as small as possible in a lossless manner. This is an option that should be turned on only for release builds since it can be time consuming to try all the variants. However, this compression can be really quite significant. For example, in the simple set of icons in the test program (which you download when you download the source for this library) compresses from an image file of 99KB to 25KB. This is with just four source images.

Please note, compression is performed with a variant of the <a href=" https://archive.codeplex.com/?p=nquant">nQuant library</a>, to whom we give all due credit.

## How to generate the sprites
First of all download the installer and install the software. (You can if you prefer build it directly from the source code too.)

[Installers are here](https://github.com/EngagingGear/SpriteEz/releases/tag/installers)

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
<link rel="stylesheet" href="./sprite.css">
```

The third file does not need to be copied. It is a convenience for the programmer. It shows all the icons and underneath gives an example of how to use that icon. You can click on the text to copy it to the clipboard.

## How to use the Sprites
The sprites generate several CSS classes. The class names are based on the original filename of the image file. Let's say for example, we have two images called left.png and right.png, perhaps the images are arrows.  For each image four classes will be created:

* left_N: this is the regular image for the left icon
* left_D: this is the disabled image for the left icon
* left_H: this is the highlighted image for the left icon
* left: this is an class that shares all the preceding icons in one class.

(Please note, you can change these suffixes to something else in the config file described later, but these are the defaults.)

The last class combines the other the other three:
* When the element is :hover it shows the highlighted image
* When the element is :disabled it shows the disabled image
* Otherwise it shows the regular image.

So to use this image we might use something like:
```
<div class="sprite-ez left"><div>
```
Note we must use the `sprite-ez` class too since both must be used to set the class for this div.
Of course you can customize what that class name is in the configuration parameters given below

Please note that the _D and _H files are automatically generated if the images of that name do not exist. However, if the user wants a customized disabled image, for example, they would simply include a left_D.png file in the images passed to SpriteEz and that one would automatically be used instead of a generated image.

If the image is inline you can simply use an inline block instead. SpriteEz makes this easy by adding a class:

<div class="sprite-ez-inline left"></div>

## Options
Options for SpriteEz can either be given in the command line or in a config file. For the config file you can call this command:
```
SpriteEz -config config.json
```
The config file is simply a json with the same names at the parameter:

```
{ img-file: mysprite.png; css-file: mysprite.css; }
```

The option names on the command line are the same as the properties in the config file, so you may use either. (Though the command line overrides options in the config file:

* img-file -- default: "sprite.png". This is the name of the image file that is generated.
* css-file -- default "sprite.css". This is the name of the css file that is generated.
* help-file -- default "sprite.html". This is the name of the help html file that shows how to use the classes.
* highlight -- default "true". If true then highlight images are generated when they are missing.
* disable -- default "true". If true then disabled images are generated when they are missing.
* generate-help -- default "true". If true it generates the sprite.html file.
* hmultiplier -- default "1.2". This is the multiplier that is applied to the brightness in the auto-generated highlight images.
* dmultiplier -- default "1.0". This is the multiplier that is applied to the brightness in the auto-generated disabled images.
* image-class -- default "sprite-ez". This is the name of the css class that is needed to preceed the image css class.
* gray-pixel-threshold -- default "0.0118". This is a threshold used to determine when a pixel is gray. Gray pixels are not adjusted for highlight or gray, since they tend to just become black, which leads to shadows losing their subtlty. This figure is the percentage band between R, G and B channels to determine if a pixel is considered close enough to be gray.
* highlighted-suffix -- default: "_H". This is the suffix to the class that indicates that the highlight image should be used. When this suffix is given on an image file it is assumed to be the highlighted version of the image, so no highlight is generated.
* disabled-suffix -- default: "_D". This is the suffix to the class that indicates that the disabled image should be used. When this suffix is given on an image file it is assumed to be the disabled version of the image, so no disabled is generated.
* normal-suffix -- default: "_N". This is the suffix to the class that indicates that the normal image should be used.
* generate-with-filters -- default: "false". If this is true, the highlight and gray color changes are done not with images by with CSS adjustments.
* out-dir: normally the sprite.png, sprite.css and sprite.html file will be generated in the same folder as the images (specifically, the same folder as the folder containing the first image listed) unless overridden by the parameters above. However, if you set out-dir they will instead be created in that folder.
* compress -- default: "false". When specified SpriteEz tries very hard to compress the png file as small as possible. Please note that this can be quite a time consuming process since it tries multiple algorithms to find the one the gives the best result, so this is only recommended for release builds.
* embedded -- generates CSS rules with embedded images rather than url references. See the section on Embedded Images


The next group of options specify what a line in the CSS file looks like. It uses various macros to substitute the necessary parts. $$NAME$$ is the name of the image (that is to say the filename, stripped of PNG or GIF.) $$IMAGE_CLASS$$ is the name of the image class specified with the image-class option. $$CSS$$ is the CSS generated to access the sprite. $$FILE$$ is the value of the img-file parameter.

* ntemplate -- Default `".$$IMAGE-CLASS$$.$$NAME$$, .$$IMAGE-CLASS$$.$$NAME$$_N { $$CSS$$ }"`. Template for normal image.
* htemplate -- `".$$IMAGE-CLASS$$.$$NAME$$:hover, .$$IMAGE-CLASS$$.$$NAME$$_H {$$CSS$$ }"`. Template for highlight image.
* dtemplate -- `".$$IMAGE-CLASS$$.$$NAME$$:disabled, .$$IMAGE-CLASS$$.$$NAME$$_D { $$CSS$$ }"`. Template for disabled image.
* imgtemplate -- `".$$IMAGE-CLASS$$ { background-image: url('./$$FILE$$') !important; background-repeat: no-repeat !important; }"`. Template for the shared class applied to all images.


The next group of options specify whether generated sprite images will be scaled for different screen sizes

* auto-size-xs scaleFactor  -- adds sprite image scaled by scaleFactor and creates media breakpoint for extra small screens in resulting css file 
* auto-size-sm scaleFactor  -- adds sprite image scaled by scaleFactor and creates media breakpoint for small screens in resulting css file
* auto-size-md scaleFactor  -- adds sprite image scaled by scaleFactor and creates media breakpoint for medium screens in resulting css file
* auto-size-lg scaleFactor  -- adds sprite image scaled by scaleFactor and creates media breakpoint for large screens in resulting css file
* auto-size-xl scaleFactor  -- adds sprite image scaled by scaleFactor and creates media breakpoint for extra large in resulting css file
* auto-size-xxl scaleFactor -- adds sprite image scaled by scaleFactor and creates media breakpoint for very big screens in resulting css file


## Types of image supported
SpriteEz currently supports non animated PNG and GIF files. These are the common types of file used for this. It is incompatible with jpg or other photographic image formats, and that is by design. Currently SVG is not supported, however this is a planned future enhancement.

## Embedded Images
Normally SpriteEz generates a sprite image as one large image and then references parts of it. This image is a standard png file. However, SpriteEZ also has the ability to generate embedded images. With this technique the image is actually stored within the CSS file itself, there is not separate image file. For example:

```
.sprite-ez.calculator, .sprite-ez-inline.calculator,.sprite-ez.calculator_n {
    background-image: url(data:image/png;charset=utf-8;base64,iVBORw0KGgoAAAANSUhEUgA...5CYII=);
    background-repeat: no-repeat;
    background-position: center;
    height: 48px;
    width: 100%;
}
```

You will see that this CSS line doesn't reference an external png file, rather it embeds the data, here it is iVBORw0KGgoAAAANSUhEUgA...5CYII=, where the ... indicates data shortened since it would be hard to fit on this page.

This offers a major advantage, which is that some clients will not show images referenced like that (email clients for example.) References images are often used by tracking software to determine when a recipient opens an email, and, to protect their privacy, some email clients simply block references to external image files.

However, using these embedded images they will appear in html email clients without the security implications. 

## Autoresizable Images
If at least one of auto-size- parameters is set then the sprite image scales by specified scale factor will be created for each of auto-size- parameters. 
The css file will be created created for each of specified auto-size- parameters
The main sprite css file will include entry with media breakpoint constraint for each of specified sizes.
For example, user specified following auto-size- parameters:
1.  "auto-size-xs":  0.33, 
2.	"auto-size-md":  0.5, 
3.	"auto-size-lg":  1 

The application will generate three sets of sprite sprite images:
1.	sprite-xs.img and sprite-xs.css
2.	sprite-md.img and sprite-md.css
3.	sprite-lg.img and sprite-lg.css
Each of the sprite images will be scaled by the scale factor specified in parameters (0.33, 0.5, 1).
At the end the main sprite.css file with the following content will be created.

```
@import url('./sprite-xs.css') (min-width: 0px) and (max-width: 767px);
@import url('./sprite-md.css') (min-width: 768px) and (max-width: 991px);
@import url('./sprite-lg.css') (min-width: 992px) and (max-width: 10000px);
``` 
It means that only the image that fits better to the user's device screen size will be used by browser

The application supports following screen sizes:
-	xs	-- Resolves to 0-575px range
-	sm	-- Resolves to 576px screen size
-	md	-- Resolves to 768px screen size
-	lg	-- Resolves to 992px screen size
-	xl	-- Resolves to 1200px screen size	
-	xxl	-- Resolves to 1400px screen size	

If some of the sizes are missing in parameters then the media breakpoint constraint will be defined by range from current size to the nearest higher size.
