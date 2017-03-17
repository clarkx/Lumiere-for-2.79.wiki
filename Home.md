# **Lumiere**

## Interactive Lighting add-on for Blender cycles.
(Preview : https://www.youtube.com/watch?v=ZF3Xf5lxZOk&list=PLG2jIUa3pBt5XRYJjSi6UA5PWUitH2Rud)
****
Position your light based on its reflection directly on your model interactively.
All the nodes will be created automatically, and all the options will be at your disposal in the UI panel.

**Lumiere** can manage :
- Point light
- Sun
- Spot light
- Area light
- Panel / Softbox (mesh light)

> For all this lights, the contribution of the **projector** will give you the ability to project a texture, diffuse or smooth your light to mimic a real softbox or obtain a particular reflection.

But **Lumiere** can also manage :
- Sky background
- Environment background (HDRI).

> Like for the lights, the background environments can be control and manage interactively using the reflection.

### Create a new light : 

From the list in the upper part, select the type of your light, then, click on **"New"**.

![List of the lights](https://cloud.githubusercontent.com/assets/10100090/23961786/52057472-09ac-11e7-924d-b59b9aaaa2e9.png)
 

> The 3DView corresponding to your panel will be framed in red (default color of the HUD : can be change in the preferences). This mean that this 3DView will be your interactive window to use **Lumiere**.

In your interactive window, use **"CTRL + Left Click"** on a object to add your light. Your light will be created and positioned automatically based on the reflection from your 3DView angle and the targeted object. The light will be automatically parented to the targeted object.

You are now in interactive mode. To exit from the interactive mode, use **"Right Click"** or **"Escape"**. 

In the **Lumiere** add-on panel, you will see a new box with some standard informations :

![](https://cloud.githubusercontent.com/assets/10100090/23963835/d6e949ec-09b2-11e7-9035-d2b2b984bfae.png)

#### Interactive mode : ![interactive_mode](https://cloud.githubusercontent.com/assets/10100090/12847889/c100eac0-cc16-11e5-8b45-62334a23d06f.png) 

Click on this icon to start the interactive mode, this will select your light and let you control it in the interactive window. 

**"Left mouse button"** : Align the light with the reflection or the normal of the target object (see **"N"** option).

![Interactive mode](https://cloud.githubusercontent.com/assets/10100090/23964942/967d958a-09b6-11e7-9f23-82b6d18f5be0.gif)

In the interactive window, you can use some modal options using this keys (can be change in the preferences) :

**"CTRL + LMB"** : Create a new light.

**"ALT + Mouse move"** : Range of the light from the targeted object.

**"E"** : Energy of the light.

**"N"** : Alternate the compute angle from the **View** to the **Normal** of a face of the object(try on a plane object to see the difference).

**"F"** : Alternate the falloff types (*Quadratic*, *Linear*, *Constant*)

**"R"** : Rotate the light on the **Z** axis

**"RR"** : Rotate the light on the **Y** axis

**"RRR"** : Rotate the light on the **X** axis

**"G"** : Grab the light and orbit around the target point :

Grid mode :

**"↑"** : Add a row 

**"↓"** : Remove  arow

**"→"** : Add a column

**"←"** : Remove a column

#### Ghost mode : ![ghost mode](https://cloud.githubusercontent.com/assets/10100090/23966958/7fea532e-09bd-11e7-85b3-c78a35ba10bd.jpg)

Click on this icon to show only this light. The others lights will be hidden, their icon will be change like this : ![hide by ghost mode](https://cloud.githubusercontent.com/assets/10100090/23966959/7ffd2f58-09bd-11e7-85ac-5744ea4440b9.jpg)

Click again to make them all visible.

![ghost mode](https://cloud.githubusercontent.com/assets/10100090/23966741/ce9105aa-09bc-11e7-99bd-6fce5ce1b8c7.gif)

#### Hide light : ![visible light](https://cloud.githubusercontent.com/assets/10100090/23972455/12fd414e-09d2-11e7-93de-89800f0564fb.jpg)

Click on this icon to hide the light from the scene. The icon will change : ![hide light](https://cloud.githubusercontent.com/assets/10100090/23972457/15443eee-09d2-11e7-8747-c75c113bf6ac.jpg)
Click again on it to make the light visible.


#### Remove light : ![Remove light](https://cloud.githubusercontent.com/assets/10100090/24017250/8203f85e-0a8f-11e7-9e6d-e6b482e0913c.jpg)

This icon will appear only on the selected light. It will help you to remove quickly a light from the scene. You can do it using **"X"** or **"Delete"** but it can be painful because a light will be constructed with at least 2 objects : The **light** and an **empty**. But if you add a projector, you can have 4 objects : The **light** and an **empty**, the **back projector** and the **front projector**.

![Light construction](https://cloud.githubusercontent.com/assets/10100090/24018761/8b9280d8-0a95-11e7-8a6b-5a381d6b6e46.gif)


***


# Lights parameters:

## Options :

The blender lamps options and the panel (mesh light) have some differences : 

| Blender lights | Mesh ligh |
|----------------|-----------|
|![blender lamps options](https://cloud.githubusercontent.com/assets/10100090/24053710/315d7cee-0b3a-11e7-858e-6a8e908561e4.jpg) |  ![mesh light options](https://cloud.githubusercontent.com/assets/10100090/24053704/2f15f43e-0b3a-11e7-8863-2ffb947e8382.jpg)

#### Reflection : View / Normal

Compute the light position from the angle view or the normal of the object.
- View   : The light will be positioned from the angle of the screen 3dView and the target face of the object.
- Normal : The light will be positioned in parralel to the normal of the face of the targeted object.

#### Roundness : 0 -> 1
Smooth the edges of the projector / softbox.
- 0 = Square
- 1 = Round

#### Segments : 0 --> Inf
Number of segments for round edges of the panel.

#### Target : Object in the visible layer the light will always target
This is useful if you have many objects which can obstruct your view. For example,  if you want to target an object behind the front object, like the background, select the background as your target. This way, the front object will be ignore by this light when you will use the interactive mode.

#### Falloff : Define how light intensity decreases over distance
- Quadratic: leave strength unmodified if smooth is 0.0 and corresponds to reality.
- Linear   : distance to the light have a slower decrease in intensity.
- Constant : distance to the light have no influence on its intensity.

#### Smooth : 0.0 --> no smoothing // higher values smooth more.
Smooth intensity of light near light sources. This can avoid harsh highlights, and reduce global illumination noise. 

#### MIS : Multiple Important Sample
This is especially useful on large objects that emit little light compared to other light sources. For example if you mix a large panel ambient light for soft shadows and a tiny panel key light for very harsh shadows, this will result with a lot of noise if the **MIS** is enable on the two lights.

#### Shadows : Enable // Disable lamps to cast shadow
This is only for the blender lights. 

#### Diffuse : Enable // Disable lights to diffuse light

#### Specular : Enable // Disable lights to be seen in reflection

## Material :

### Color : 

![Material color](https://cloud.githubusercontent.com/assets/10100090/24057607/3679b108-0b48-11e7-8589-8a727a933847.jpg)

#### Color icon : Click on the icon to change the base color emitted by the light
This is the same as the little color icon on the upper right off the box parameter.

#### Reflector : Change the light to a reflector (no emission) 
This is only for the panel lights. 

This is use in photography for bouncing light in shadow areas. When black, can be use to block light.

### Gradient : 

![Material gradient](https://cloud.githubusercontent.com/assets/10100090/24057967/acf28624-0b49-11e7-823b-7393d290781b.jpg)

#### Gradient type : Apply different shapes of texture gradient
- NONE : Use the left color-stop or if the gradient is only used for random.
- LINEAR : Gradient apply from left to right.
- QUADRATIC : Gradient apply following the shape of the object.
- EASING : Gradient apply following the shape of the object as QUADRATIC but much faster.
- DIAGONAL : Gradient apply from top-left to bottom-right in diagonal, following the overall shape.
- SPHERICAL : Gradient apply in a spherical shape.
- QUADRATIC_SPHERE : Gradient apply in a spherical shape smoother than SPHERICAL.
- RADIAL : Gradient apply in a radial shape (360°) counterclockwise.

#### Repeat gradient : - inf --> + inf
Repeat the texture gradient. 

#### Color ramp widget : Apply a range of colors based on color-stops
Add color-stops to create a range of colors which will be used in the gradient.

> **Color Mode** : Selection of the color space used for interpolation.
>
> **RGB** : Blends color by mixing each color channel and combining.
>
>  **HSV/HSL** : Blends colors by first converting to HSV or HSL, mixing, then combining again
>
> This has the advantage of maintaining saturation between different hues, where RGB would de-saturate, this allows for a > richer gradient.

#### Random : 0 --> inf
When using lights in grid form, this will allow you to add some randomness for each light. 0 will only use the left color-stop. The more random you add, the more the color will be like the last color-stop.

![Random example](https://cloud.githubusercontent.com/assets/10100090/24062529/3f64edf0-0b5c-11e7-8189-af25b18f2e94.gif)

### Texture : 

![Material texture](https://cloud.githubusercontent.com/assets/10100090/24063924/1211f2b6-0b62-11e7-9f13-76afdca0a3ef.jpg)

#### Texture filename : Open a texture using the folder icon
Use an image texture to emit light, think about a TV screen. Can be useful with an .hdr or .exr texture with exposure value.

#### Texture options : Extend the image texture options 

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
  <dt>Repeat U* :</dt>
  <dd>Repeat the texture on U.</dt>
  <dt>Repeat V :</dt>
  <dd>Repeat the texture on V.</dt>
</dl>

#### Use random : Extend and apply the random options
When using lights in grid form, this will allow you to add some randomness for each light using the Color ramp widget from the gradient option. 0 will only use the left color-stop. The more random you add, the more the color will be like the last color-stop.
<dl>
  <dt>Add</dt>
  <dd>adding blue to blue keeps it blue, but adding blue to red makes purple. White already has a full amount of blue, so it stays white. Use this to shift a color of an image. Adding a blue tinge makes the image feel colder.</dd>
  <dt>Subtract</dt>
  <dd>Taking Blue away from white leaves Red and Green, which combined make Yellow. Taking Blue away from Purple leaves Red. Use this to desaturate an image. Taking away yellow makes an image bluer and more depressing.</dd>
  <dt>Multiply</dt>
  <dd>Black (0.00) times anything leaves black. Anything times White (1.00) is itself. Use this to mask out garbage, or to colorize a black-and-white image.</dd>
  <dt>Hue</dt>
  <dd>Shows you how much of a color is in an image, ignoring all colors except what is selected: makes a monochrome picture (style &#8216;Black &amp; Hue&#8217;).</dd>
  <dt>Mix</dt>
  <dd>Combines the two images, averaging the two.</dd>
  <dt>Lighten</dt>
  <dd>Like bleach makes your whites whiter. Use with a mask to lighten up a little.</dd>
  <dt>Difference</dt>
  <dd>Kinda cute in that it takes out a color. The color needed to turn Yellow into White is Blue. Use this to compare two very similar images to see what had been done to one to make it the other; sorta like a change log for images. You can use this to see a watermark (see <a class="reference internal" href="#watermark-images">Watermark images</a>) you have placed in an image for theft detection.</dd>
  <dt>Darken</dt>
  <dd>with the colors set here, is like looking at the world through rose-colored glasses.</dd>
</dl>