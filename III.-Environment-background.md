# Environment parameters:

## Definition: 
What's an <strong>environment background</strong> in <strong>Lumiere</strong> ?
<p>
An <strong>environment background</strong> is a world environment that give you the ability to use an image texture for lighting your scene in a realistic way using image based lighting. Think of it as a dome that will surround all your scene and will project light from any direction on 360°. If a realistic image of a landscape with light information (<strong>High Dynamic Range</strong> or <b>HDR</b>) is used, then each pixel will potentially contribute to the lighting of your objects. The sun will have the stronger light information, and will give lot lot of light and sharp shadows, when the blue sky will contribute to the lighting in a soft way, giving the shadows a nice bluish coloration. 
</p> 
<p>
You can find many free <b>HDR</b> image. For example : 

- [cloud.blender.org](https://cloud.blender.org/p/hdri) (need subscription)
- [www.hdrlabs.com](http://www.hdrlabs.com/sibl/archive.html)
- [www.openfootage.net](http://www.openfootage.net/hdri-panorama/) (check the low-res)
- [hdrmaps.com](http://hdrmaps.com/freebies?price=-)
- [www.ronenbekerman.com](http://www.ronenbekerman.com/10-free-hdri-spherical-skies-maps/)
- [noemotionhdrs.net](http://noemotionhdrs.net/index.html)
</p>
<p>
If an <b>HDR</b> image is recommended, you can use any image in any format known by Blender, but the quality of the lighting will be much lower.
</p>

# Environment parameters:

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

### Environment // Background : 

<p>
The environment is the color or image that will be use for the lighting. By default, it is used in the background and the reflections, but you can unlock that and use another color or image for background and reflection.
</p>

![Environment for background and reflection](https://cloud.githubusercontent.com/assets/10100090/24113540/6c023a6e-0d9d-11e7-9f2f-cca30c80be60.gif)<br>
<sub>Blue color use for lighting, background and reflection. Then blue color for lighting and green for background and reflection</sub>

<dl>
<dt>Align to pixel : Image only</dt>
<dd>Allow you to select a pixel and to use it as the target in your interactive mode to rotate the image (environment or background). For example, use it on the sun pixel of your image to quickly align the light source </dd>

![Environment interactive](https://cloud.githubusercontent.com/assets/10100090/24122164/1c72fdda-0dbb-11e7-9fdd-c82b1b5dde3b.gif)

<dl>
<dt>Image / Color : </dt>
<dd>Color or image (<b>HDR</b> is recommended) that will be used for lighting your scene. The <strong>background</strong> will not contribute to the lighting, it is recommended to use a format with less impact on memory.</dd>
<dt>Rotation : -360° --> 360°</dt>
<dd>Rotate your image on Z axis and 360°. Will be update automatically when using the interactive mode.</dd>
<dt>Lock rotation : <img src="https://cloud.githubusercontent.com/assets/10100090/24169567/568815c8-0e7e-11e7-886f-95def084a013.jpg" alt="Lock icon">  </dt>

<dd>Lock the rotation of the <strong>environment</strong> or <strong>background</strong> on each other. Useful when the two images are aligned, you only need to rotate one, the second will follow the rotation.</dd>

<dt>Texture options : </dt>
<dd>Extend the image texture options.</dt>

<dl>
<dt>Brightness :</dt>
<dd>Increase the overall brightness of the image.</dd> 
<dt>Contrast :</dt> 
<dd>Make brighter pixels brighter, but keeping the darker pixels dark.</dd> 
<dt>Gamma :</dt>
<dd>Apply an exponential brightness factor to the image.</dd> 
<dt>Hue :</dt>
<dd>Specifies the hue rotation of the image from 0 to 1.</dd>
<dt>Saturation :</dt>
<dd>A saturation of 0 removes hues from the image, resulting in a grayscale image. A shift greater than 1.0 increases saturation.</dd>
<dt>Value :</dt>
<dd>Value is the overall brightness of the image. Increasing values shift an image darker/lighter.</dd>
</dl>

<dt>Projection type : </dt>
<dd>Type of the projection of your environment image <strong>Equirectangular</strong> (rectangular) or <strong>Mirror Ball</strong> (spherical).</dd>
<dt>Reset :</dt>
<dd>Initialize the options to their default value.</dd>
<dt>Hdri for background : </dt>
<dd>Enable this option to specify if you want to use this color or image as background and/or reflection. Disable if you want to use another color or image for background and/or reflection.</dd>


## Transform:
<p>
The transform section let you change the widget by a real Sun light. This is very convenient when the image lighting is not producing enough light for sharp shadows or to add another diffuse color light source like a bluish sky.
</p>

![Environment transform option](https://cloud.githubusercontent.com/assets/10100090/24329904/870fedea-1213-11e7-8cdc-bef43c8dc718.jpg)

