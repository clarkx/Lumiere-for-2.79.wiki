# Lights parameters:
In the light items list, make sure to select the light : 

![light_parameters](https://user-images.githubusercontent.com/10100090/28250077-a13131f6-6a61-11e7-937e-2a5e09b5b5ed.gif)

## Options :

The blender lamps options and the panel (mesh light) have some differences : 

| Blender lights | Mesh ligh |
|----------------|-----------|
|![blender lamps options](https://user-images.githubusercontent.com/10100090/28250100-f4ace348-6a61-11e7-8b9f-e5d0ad247e61.jpg) |  ![mesh light options](https://user-images.githubusercontent.com/10100090/28249936-6c592c2e-6a5f-11e7-896d-509bba3cc82f.jpg) |
<dl>
<dt>Reflection : View / Normal</dt>
<dd>Compute the light position from the angle view or the normal of the object.</dd> 
<ul>
<li><strong>View</strong>   : The light will be positioned from the angle of the screen 3dView and the target face of the object.</li>
<li><strong>Normal</strong> : The light will be positioned in parallel to the normal of the face of the targeted object.</li>
</ul>

<dt>Invert : </dt>
<dd>Invert the position of the light. Useful to put the light in the back of an object.</dd> 

<dt>Roundness : 0 --> 1</dt>
<dd>Smooth the edges of the <strong>panel light</strong> to change the shape from square to round.</dd> 
<ul>
<li><strong>0</strong> = Square</li>
<li><strong>1</strong> = Round</li>
</ul>
      
<dt>Segments : 0 --> 100</dt>
<dd>Number of segments to smooth the edges of the <strong>panel light</strong>.</dd>       

<dt>Target : Object in the visible layer the light will always target</dt>
<dd>This is useful if you have many objects which can obstruct your view. For example,  if you want to target an object behind the front object, like the background, select the background as your target. This way, the front object will be ignore by this light when you will use the interactive mode.</dd>
 
    
<dt>Falloff : Define how light intensity decreases over distance</dt>
<ul>
<li><strong>Quadratic</strong>: leave strength unmodified if smooth is 0.0 and corresponds to reality.</li>
<li><strong>Linear</strong>   : distance to the light have a slower decrease in intensity.</li>
<li><strong>Constant</strong> : distance to the light have no influence on its intensity.</li>
</ul>
<dt>Smooth : 0.0 --> no smoothing // higher values smooth more.</dt>
<dd>Smooth intensity of light near light sources. This can avoid harsh highlights, and reduce global illumination noise.</dd>    

<dt>MIS : Multiple Important Sample</dt>
<dd>This is especially useful on large objects that emit little light compared to other light sources. For example if you mix a large panel ambient light for soft shadows and a tiny panel key light for very harsh shadows, this will result with a lot of noise if the <strong>MIS</strong> is enable on the two lights.</dd>  
<dt>Shadows : Enable // Disable lamps to cast shadow</dt>
<dd>This is only for the blender lights. </dd>   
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
<dd>This is the same as the little color icon on the upper right off the box parameter.</dd> 
<dt>Reflector : Change the light to a reflector (no emission) </dt>
<dd>This is only for the panel lights. This is use in photography for bouncing light in shadow areas. When black, can be use to block light.</dd>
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

<dl>
<dt>Color Mode :</dt>
<dd>Selection of the color space used for interpolation.</dd>
<dt>RGB :</dt>
<dd>Blends color by mixing each color channel and combining.
<dt>HSV/HSL :</dt>
<dd>Blends colors by first converting to HSV or HSL, mixing, then combining again. This has the advantage of maintaining saturation between different hues, where RGB would desaturate, this allows for a > richer gradient.</dd>
</dl>

<dl>
<dt>Random : 0 --> inf</dt>
<dd>When using lights in grid form, this will allow you to add some randomness for each light. 0 will only use the left color-stop. The more random you add, the more the color will be like the last color-stop.</dt> 
</dl>

![Random example](https://cloud.githubusercontent.com/assets/10100090/24062529/3f64edf0-0b5c-11e7-8189-af25b18f2e94.gif)

### Texture : 

![Material texture](https://cloud.githubusercontent.com/assets/10100090/24063924/1211f2b6-0b62-11e7-9f13-76afdca0a3ef.jpg)

<dl>
<dt>Texture filename : Open a texture using the folder icon</dt>
<dd>Use an image texture to emit light, think about a TV screen. Can be useful with an .hdr or .exr texture with exposure value.</dd>
<dt>Texture options :</dt>
<dd>Extend the image texture options.</dd> 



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
<dt>Repeat U :</dt>
<dd>Repeat the texture on U.</dd>
<dt>Repeat V :</dt>
<dd>Repeat the texture on V.</dd>
<dt>Reset :</dt>
<dd>Initialize the options to their default value.</dd>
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

| Blender lights | Mesh ligh |
|----------------|-----------|
|![Lamp transform options](https://cloud.githubusercontent.com/assets/10100090/24074231/dbc3d0f0-0c04-11e7-9aa0-f89b21e68094.jpg) |  ![Mesh transform options](https://cloud.githubusercontent.com/assets/10100090/24074215/6feb1b22-0c04-11e7-8cd1-8e21392929ac.jpg)

<dl>
<dt>Keep ratio : Only for the mesh lights</dt>
<ul>
<li><strong>With range</strong> : This will keep the aspect / scale of the reflection on your object, i.e., when you will take away your light from the target, the reflection will not shrink if <strong>keep ratio</strong> is on, for that, your light will be scale accordingly to the distant from the targeted object.</li>
<li><strong>With scale</strong> : This will keep the same amount of light / energy emitted by the light, i.e., when you decrease the size of your light, the scene will not darken, the strength of the light will be adjusted accordingly to the size of your light.</li>
</ul>
<dt>Change to :</dt>
<dd>Allow you to change your light to another one from the list (no environment or sky light).</dd> 
<dt>Range :</dt>
<dd>Increase or decrease the distant of your light from the targeted object.</dd> 
<dt>Row :</dt>
<dd>Toggle a grid of light by adding a row.</dd> 
<dt>Col :</dt>
<dd>Toggle a grid of light by adding a column.</dd> 
<dt>Gap :</dt>
<dd>If a grid of light exist, will increase or decrease the gap between the rows or the columns.</dd> 
<dt>Scale:</dt>
<ul>
<li><strong>Mesh light (panel) // Area light</strong> : Scale your light on the X or Y axis.</li>
<li><strong>Point // Sun</strong> : Soften or harden the shadow of the light.</li>
<li><strong>Spot </strong> :</li>
<ul>
<li><strong>Scale X/Y</strong> : Scale the size of the cone.</li>
<li><strong>Shadow size</strong> : Soften or harden the shadow of the light.</li>
<li><strong>Blend</strong> : Soften the edges of the cone.</li>
</ul>
</ul>
</dl>

## Export :
The export option give you the ability to save all your lights in a file named <strong><b>lumiere_dictionary.json</b></strong> (JavaScript Object Notation format). You can export individual light or all the lights within a group.
This file will be in in the addons directory of blender :

\Users\YourUserName\AppData\Roaming\Blender Foundation\Blender\2.78\scripts\addons\

To export a light, just click on the export icon:

![export_a_light_options1](https://user-images.githubusercontent.com/10100090/28250277-b004f0d4-6a64-11e7-8ebc-9c0106ba2f0a.png)

You can give a short description of your light, that will be display in the import panel.

## Groups:

![blender_2017-07-16_22-23-34](https://user-images.githubusercontent.com/10100090/28251046-7577a694-6a75-11e7-9d3b-4e2b9af558b5.jpg)

Gather your lights into one or multiple groups, give you the ability to export/import quickly several lights in one time.

![create_new_group](https://user-images.githubusercontent.com/10100090/28250969-3e7c3d36-6a74-11e7-8467-cdd5ecaf4039.png)
![export_a_light_options2](https://user-images.githubusercontent.com/10100090/28251027-08725634-6a75-11e7-9518-34483f857bca.png)

<dl>
<dt>Create : </dt>
<dd>Create a new group. Only option if there is no group in the scene.</dd>  

<dt>Add : </dt>
<dd>Add your light to an existing group. Use the list to select your group, then click on <strong>Add to</strong> button.</dd>  

<dt>Remove : </dt>
<dd>Remove the light from this group.</dd>
</dl>
