# **Lumiere**
## Interactive Lighting add-on for Blender cycles.
(Preview : https://www.youtube.com/watch?v=ZF3Xf5lxZOk&list=PLG2jIUa3pBt5XRYJjSi6UA5PWUitH2Rud)
****

## Installation :
- Click on the script "Lumiere_beta.py",
- Click on the "RAW" button to see the script in your web browser,
- Right Click "Save as...", to save the script with the ".py" extension on your computer (ie: "Lumiere_beta.py")
- In the blender preferences, click on the "Add-ons" tab then on "Install from file..." to open the file browser,
- Select the file you just have save "Lumiere_beta.py" to finish the installation.
- A new tab "Lumiere" should appear.
****

Position your light based on its reflection directly on your model interactively.
All the nodes will be created automatically, and all the options will be at your disposal in the UI panel.
<dl>
<dt><b>Lumiere</b> can manage :</dt>
<ul>
<li>Point light</li>
<li>Sun</li>
<li>Spot light</li>
<li>Spot light</li>
<li>Area light</li>
<li>Panel / Softbox (mesh light)</li>
</ul>
<dd>For all this lights, the contribution of the <strong>projector</strong> will give you the ability to project a texture, diffuse or smooth your light to mimic a real softbox or obtain a particular reflection.</dd>

<dt>But <b>Lumiere</b> can also manage :</dt>
<ul>
<li>Sky background</li>
<li>Environment background (HDRI)</li>
</ul>
<dd>Like for the lights, the background environments can be control and manage interactively using the reflection.</dd>
<dt>Create a new light : </dt>
<dd>From the list in the upper part of the panel, select the type of your light, then, click on <strong>"New"</strong>.</dd>
</dl>

![List of the lights](https://cloud.githubusercontent.com/assets/10100090/23961786/52057472-09ac-11e7-924d-b59b9aaaa2e9.png)
 
<dl>

  <dd>The 3DView corresponding to your panel will be framed in red (default color of the HUD : can be change in the preferences). This mean that this 3DView will be your interactive window to use <b>Lumiere</b>.</dd>

  <dd>In your interactive window, use <strong>"CTRL + Left Click"</strong> on a object to add your light. Your light will be created and positioned automatically based on the reflection from your 3DView angle and the targeted object. The light will be automatically parented to the targeted object.</dd>

  <dd>You are now in interactive mode. To exit from the interactive mode, use <strong>"Right Click"</strong> or <strong>"Escape"</strong>.</dd>

  <dd>In the <b><i>Lumiere</i></b> add-on panel, you will see a new box with some standard informations :</dd>

![](https://cloud.githubusercontent.com/assets/10100090/23963835/d6e949ec-09b2-11e7-9035-d2b2b984bfae.png)

  <dt>Interactive mode : </dt>

![interactive_mode](https://cloud.githubusercontent.com/assets/10100090/12847889/c100eac0-cc16-11e5-8b45-62334a23d06f.png) 

<dd>Click on this icon to start the interactive mode, this will select your light and let you control it in the interactive window.</dd>

<dt>"Left mouse button" : </dt>
    <dd>Align the light with the reflection or the normal of the target object (see <strong>"N"</strong> option).</dd>

![Interactive mode](https://cloud.githubusercontent.com/assets/10100090/23964942/967d958a-09b6-11e7-9f23-82b6d18f5be0.gif)


<dd>In the interactive window, you can use some modal options using this keys (can be change in the preferences) :</dd>


<ul>
<li><strong>"CTRL + LMB"</strong> : Create a new light.</li>

<li><strong>"ALT + Mouse move"</strong> : Range of the light from the targeted object.</li>

<li><strong>"E"</strong> : Energy of the light.</li>

<li><strong>"N"</strong> : Alternate the compute angle from the **View** to the **Normal** of a face of the object(try on a plane object to see the difference).</li>

<li><strong>"F"</strong> : Alternate the falloff types (*Quadratic*, *Linear*, *Constant*)</li>

<li><strong>"R"</strong> : Rotate the light on the **Z** axis</li>

<li><strong>"RR"</strong> : Rotate the light on the **Y** axis</li>

<li><strong>"RRR"</strong> : Rotate the light on the **X** axis</li>

<li><strong>"G"</strong> : Grab the light and orbit around the target point</li>
</ul>

<dd>Grid mode :</dd>

<ul>
<li><strong>"↑"</strong> : Add a row </li>
<li><strong>"↓"</strong> : Remove  arow</li>
<li><strong>"→"</strong> : Add a column</li>
<li><strong>"←"</strong> : Remove a column</li>
</ul>
</dl>

#### Ghost mode : ![ghost mode off](https://cloud.githubusercontent.com/assets/10100090/23966958/7fea532e-09bd-11e7-85b3-c78a35ba10bd.jpg)
<dl>
<dd>Click on this icon to show only this light. The others lights will be hidden, their icon will be change like this : <img src="https://cloud.githubusercontent.com/assets/10100090/23966959/7ffd2f58-09bd-11e7-85ac-5744ea4440b9.jpg" alt="Ghost mode on"></dd>
<dd>Click again to make them all visible.</dd>
</dl>


![ghost mode](https://cloud.githubusercontent.com/assets/10100090/23966741/ce9105aa-09bc-11e7-99bd-6fce5ce1b8c7.gif)

#### Hide light : ![visible light](https://cloud.githubusercontent.com/assets/10100090/23972455/12fd414e-09d2-11e7-93de-89800f0564fb.jpg)

<dl>
<dd>Click on this icon to hide the light from the scene. The icon will change : <img src="https://cloud.githubusercontent.com/assets/10100090/23972457/15443eee-09d2-11e7-8747-c75c113bf6ac.jpg" alt="Hide light"></dd>
<dd>Click again on it to make the light visible.</dd>
</dl>

#### Remove light : ![Remove light](https://cloud.githubusercontent.com/assets/10100090/24017250/8203f85e-0a8f-11e7-9e6d-e6b482e0913c.jpg)

<dl>
<dd>This icon will appear only on the selected light. It will help you to remove quickly a light from the scene. You can do it using <strong>"X"</strong> or <strong>"Delete"</strong> but it can be painful because a light will be constructed with at least 2 objects : The <strong>light</strong> and an <strong>empty</strong>. And if you add a projector, you can have 4 objects : The <strong>light</strong>, an <strong>empty</strong>, the <strong>back projector</strong> and the <strong>front projector</strong>.</dd>
</dl>


![Light construction](https://cloud.githubusercontent.com/assets/10100090/24018761/8b9280d8-0a95-11e7-8a6b-5a381d6b6e46.gif)


***


# Lights parameters:

## Options :

The blender lamps options and the panel (mesh light) have some differences : 

| Blender lights | Mesh ligh |
|----------------|-----------|
|![blender lamps options](https://cloud.githubusercontent.com/assets/10100090/24053710/315d7cee-0b3a-11e7-858e-6a8e908561e4.jpg) |  ![mesh light options](https://cloud.githubusercontent.com/assets/10100090/24053704/2f15f43e-0b3a-11e7-8863-2ffb947e8382.jpg)
<dl>
  <dt>Reflection : View / Normal</dt>
    <dd>Compute the light position from the angle view or the normal of the object.</dt> 
      <ul>
        <li>View   : The light will be positioned from the angle of the screen 3dView and the target face of the object.</li>
        <li>Normal : The light will be positioned in parralel to the normal of the face of the targeted object.</li>
      </ul>

  <dt>Roundness : 0 -> 1</dt>
    <dd>Smooth the edges of the projector / softbox.</dt> 
      <ul>
        <li>0 = Square</li>
        <li>1 = Round</li>
      </ul>
      
  <dt>Segments : 0 --> Inf</dt>
    <dd>Number of segments for round edges of the panel.</dt>       

  <dt>Target : Object in the visible layer the light will always target</dt>
    <dd>This is useful if you have many objects which can obstruct your view. For example,  if you want to target an object behind the front object, like the background, select the background as your target. This way, the front object will be ignore by this light when you will use the interactive mode.</dt>  
    

  <dt>Falloff : Define how light intensity decreases over distance</dt>
      <ul>
        <li>Quadratic: leave strength unmodified if smooth is 0.0 and corresponds to reality.</li>
        <li>Linear   : distance to the light have a slower decrease in intensity.</li>
        <li>Constant : distance to the light have no influence on its intensity.</li>
      </ul>
      
  <dt>Smooth : 0.0 --> no smoothing // higher values smooth more.</dt>
    <dd>Smooth intensity of light near light sources. This can avoid harsh highlights, and reduce global illumination noise. </dt>     

  <dt>MIS : Multiple Important Sample</dt>
    <dd>This is especially useful on large objects that emit little light compared to other light sources. For example if you mix a large panel ambient light for soft shadows and a tiny panel key light for very harsh shadows, this will result with a lot of noise if the <strong>MIS</strong> is enable on the two lights.</dt>  


  <dt>Shadows : Enable // Disable lamps to cast shadow</dt>
    <dd>This is only for the blender lights. </dt>   

  <dt>Diffuse : Enable // Disable lights to diffuse light</dt>

  <dt>Specular : Enable // Disable lights to be seen in reflection</dt>

</dl>


## Material :
The material section is relative to the color emitted by your light. It can be a simple plain color, an image texture or a complex gradient. 
> Why bother ?

Because it's all about the details. For product photography, if a very harsh rim light can be used to detach an object from a black background, a key light need to be soften, so the reflection will not look like a strip, but a graduated soft-light.

### Color : 

![Material color](https://cloud.githubusercontent.com/assets/10100090/24057607/3679b108-0b48-11e7-8589-8a727a933847.jpg)


<dl>
  <dt>Color icon : Click on the icon to change the base color emitted by the light</dt>
    <dd>This is the same as the little color icon on the upper right off the box parameter.</dt> 

  <dt>Reflector : Change the light to a reflector (no emission) </dt>
    <dd>This is only for the panel lights. </dt>
    <dd>This is use in photography for bouncing light in shadow areas. When black, can be use to block light.</dt>
</dl>



### Gradient : 

![Material gradient](https://cloud.githubusercontent.com/assets/10100090/24057967/acf28624-0b49-11e7-823b-7393d290781b.jpg)
<dl>
<dt>Gradient type : Apply different shapes of texture gradient</dt>
<ul>
	<li>NONE : Use the left color-stop or if the gradient is only used for random.</li>
	<li>LINEAR : Gradient apply from left to right.</li>
	<li>QUADRATIC : Gradient apply following the shape of the object.</li>
	<li>EASING : Gradient apply following the shape of the object as QUADRATIC but much faster.</li>
	<li>DIAGONAL : Gradient apply from top-left to bottom-right in diagonal, following the overall shape.</li>
	<li>SPHERICAL : Gradient apply in a spherical shape.</li>
	<li>QUADRATIC_SPHERE : Gradient apply in a spherical shape smoother than SPHERICAL.</li>
	<li>RADIAL : Gradient apply in a radial shape (360°) counterclockwise.</li>
</ul>



<dt>Repeat gradient : - inf --> + inf</dt>
<dd>Repeat the texture gradient.</dd>
 
<dt>Color ramp widget : Apply a range of colors based on color-stops</dt>
<dd>Add color-stops to create a range of colors which will be used in the gradient.</dd>

</dl>

> **Color Mode** : Selection of the color space used for interpolation.
>
> **RGB** : Blends color by mixing each color channel and combining.
>
>  **HSV/HSL** : Blends colors by first converting to HSV or HSL, mixing, then combining again
>
> This has the advantage of maintaining saturation between different hues, where RGB would de-saturate, this allows for a > richer gradient.

<dl>
<dt>Random : 0 --> inf</dt>
<dd>When using lights in grid form, this will allow you to add some randomness for each light. 0 will only use the left color-stop. The more random you add, the more the color will be like the last color-stop.</dt> 
</dl>

![Random example](https://cloud.githubusercontent.com/assets/10100090/24062529/3f64edf0-0b5c-11e7-8189-af25b18f2e94.gif)

### Texture : 

![Material texture](https://cloud.githubusercontent.com/assets/10100090/24063924/1211f2b6-0b62-11e7-9f13-76afdca0a3ef.jpg)

<dl>
<dt>Texture filename : Open a texture using the folder icon</dt>
<dd>Use an image texture to emit light, think about a TV screen. Can be useful with an .hdr or .exr texture with exposure value.</dt>
<dt>Texture options :</dt>
<dd>Extend the image texture options.</dt> 
</dl>


<dl>
  <dt>Brightness :</dt>
  <dd>Increase the overall brightness of the image.</dt> 
  <dt>Contrast :</dt> 
  <dd>Make brighter pixels brighter, but keeping the darker pixels dark.</dt> 
  <dt>Gamma :</dt>
  <dd>Apply an exponential brightness factor to the image.</dt> 
  <dt>Hue :</dt>
  <dd>Specifies the hue rotation of the image from 0 to 1.</dt>
  <dt>Saturation :</dt>
  <dd>A saturation of 0 removes hues from the image, resulting in a grayscale image. A shift greater 1.0 increases saturation.</dt>
  <dt>Value :</dt>
  <dd>Value is the overall brightness of the image. Increasing values shift an image darker/lighter.</dt>
  <dt>Repeat U :</dt>
  <dd>Repeat the texture on U.</dt>
  <dt>Repeat V :</dt>
  <dd>Repeat the texture on V.</dt>
</dl>

<dl>
<dt>Use random : Extend and apply the random options</dt>
<dd>When using lights in grid form, this will allow you to add some randomness for each light using the Color ramp widget from the gradient option. 0 will only use the left color-stop. The more random you add, the more the color will be like the last color-stop.</dt> 

<dl>
<dt>blending modes</dt>
<dd>Methods for blending two colors together</dd>
<dd><p class="last">See <a class="reference external" href="https://docs.gimp.org/en/gimp-concepts-layer-modes.html">Blend Modes</a> on GIMP docs for more informations.</p></dd>
</dl>
</dl>

## Transforms: