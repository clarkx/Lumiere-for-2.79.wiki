# Environment parameters:

## Definition: 
What's an <strong>environment background</strong> in <strong>Lumiere</strong> ?
<p>
An <strong>environment background</strong> is a world environment that give you the ability to use an image texture for lighting your scene in a realistic way using image based lighting. Think of it as a dome that will surround all your scene and will project light from any direction on 360°. If a realistic image of a landscape with light information (<strong>High Dynamic Range</strong> or <b>HDR</b>) is used, then each pixel will potentially contribute to the lighting of your objects. The sun will have the stronger light information, and will give lot lot of light and sharp shadows, when the blue sky will contribute to the lighting in a soft way, giving the shadows a nice bluish coloration. 
</p> 
<p>
You can find many free <b>HDR</b> image. For example : 

- [www.hdrlabs.com](http://www.hdrlabs.com/sibl/archive.html)
- [www.openfootage.net](http://www.openfootage.net/hdri-panorama/) (check the low-res)
- [hdrmaps.com](http://hdrmaps.com/freebies?price=-)
- [www.ronenbekerman.com](http://www.ronenbekerman.com/10-free-hdri-spherical-skies-maps/)
- [noemotionhdrs.net](http://noemotionhdrs.net/index.html)
</p>
<p>
If an <b>HDR</b> image is recommended, you can use any image in any format known by Blender, but the quality of the lighting will be much lower.
</p>

# Lights parameters:

## Options :

![Environment options](https://cloud.githubusercontent.com/assets/10100090/24112818/019af528-0d9b-11e7-8a8e-e5cda5b3084c.jpg)
<dl>
<dt>Change to : None (Widget) --> Sun light</dt>
<dd>Change the widget (None) to a sun light. This will allow you to control the sharpening of the shadows or to add more light.</dd>  
<dt>Show world : </dt>
<dd>Enable // Disable the display of the world color or image in the background.</dd>
</dl>

## Material :
<p>
The material section is relative to the distribution of the colors or images you will use for the lighting, the background or the reflections. 
</p>

| Environment color | Environment images |
|----------------|-----------|
|![Environment colors](https://cloud.githubusercontent.com/assets/10100090/24115161/cb2cb816-0da2-11e7-8208-29858167fc6c.jpg)|![Environment images](https://cloud.githubusercontent.com/assets/10100090/24115160/cb0e03d0-0da2-11e7-8b0d-989f634ec2ae.jpg)

<p>
The environment is the color or image that will be use for the lighting. By default, it is used in the background and the reflections, but you can unlock that and use another color or image for background and reflection.
</p>

![Environment for background and reflection](https://cloud.githubusercontent.com/assets/10100090/24113540/6c023a6e-0d9d-11e7-9f2f-cca30c80be60.gif)

<dl>
<dt>Environment : </dt>
<dd>Color or image (<b>HDR</b> is recommended) that will be used for lighting your scene.</dd>
<dt>Hdri for background : </dt>
<dd>Enable this button to specify if you want to use this color or image as background and/or reflection. Disable if you want to use another color or image for background and/or reflection.</dd>
<dt>Background : </dt>
<dd>Color or image (<b>HDR</b> is recommended) that will be used for lighting your scene.</dd>
</dl>