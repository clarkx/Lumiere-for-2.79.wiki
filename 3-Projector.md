# Projector parameters:
In the light items list, make sure to select the projector : 

![Light items](https://cloud.githubusercontent.com/assets/10100090/24074762/53b7c242-0c0f-11e7-9310-9c12fde71d9a.gif)

## Definition: 
What's a <strong>projector</strong> in <strong>Lumiere</strong> ?
A <strong>projector</strong> can diffuse the light (like softbox), tint a light (like light filter), enclose a light (like pinpoint) or project a texture (like a projector).The <strong>projector</strong> can be convenient by default in your reflection where it can give a nice softbox form.

In Blender, a <strong>projector</strong> is just a new mesh in front of your light or that will surround your light if closed. It will be link to your light and follow its position, rotation and scale. You can not control it. You control only the light it is link to. But you can transform it using many options.

## Options : 
![Projector options](https://cloud.githubusercontent.com/assets/10100090/24076003/8844894c-0c27-11e7-9c73-c8a63d345118.jpg)

<dl>
<dt>Round : 0 -> 1</dt>
<dd>Smooth the edges of the projector to change the shape from square to round.</dd> 
<ul>
<li><strong>0</strong> = Square</li>
<li><strong>1</strong> = Round</li>
</ul>
<dt>Segments : 0 -> 100</dt>
<dd>Number of segments to smooth the projector edges.</dd> 
<dt>Diff : Enable // Disable diffuse transmission</dt>
<dd>By default, the diffuse on the <strong>projector</strong> is turn off. This is because it is using a translucent shader, which is a diffuse transmission. Turning on the diffuse will add more noise because of the light being diffuse, like a real softbox. Use it for more realistic final render.</dd> 
<dt>Spec : Enable // Disable lights to be seen in reflection</dt>

## Materials : 

### Color :

![Projector color exemple](https://cloud.githubusercontent.com/assets/10100090/24076477/02007cdc-0c32-11e7-8992-688b0ac7955a.jpg)<br>
<sub>Example of a white panel light using a bluish <strong>projector</strong> to tint the light</sub>

<dl>
<dt>Color icon : Click on the icon to change the base color diffuse by the <strong>projector</strong></dt>
<dd>Use it to filter (using dark color) or tint the color emitted by your light.</dd> 
</dl>


### Texture :

![Projector material texture](https://cloud.githubusercontent.com/assets/10100090/24076462/9e9fecea-0c31-11e7-99b8-69c5ce23cbde.jpg)![Projector texture exemple](https://cloud.githubusercontent.com/assets/10100090/24076550/bf82f4b4-0c33-11e7-9f39-2fa784f15346.jpg)<br>
<sub>Example of a bluish panel light using a black and white seamless tiling texture that will be projected</sub>

<dl>
<dt>Saturation :</dt>
<dd>A saturation of 0 removes hues from the image, resulting in a grayscale image. A shift greater 1.0 increases saturation.</dd>
<dt>Gamma :</dt>
<dd>Apply an exponential brightness factor to the image.</dd> 
<dt>Brightness :</dt>
<dd>Increase the overall brightness of the image.</dd> 
<dt>Contrast :</dt> 
<dd>Make brighter pixels brighter, but keeping the darker pixels dark.</dd> 
<dt>Invert :</dt>
<dd>Invert the colors, producing a negative.</dd>
<dt>Repeat U :</dt>
<dd>Repeat the texture on U.</dd>
<dt>Repeat V :</dt>
<dd>Repeat the texture on V.</dd>
<dt>Reset :</dt>
<dd>Initialize the options to their default value.</dd>
</dl>

#### Exemple :

|Texture material on projector|Render result|
|-----|-----|
|![Projector texture material](https://cloud.githubusercontent.com/assets/10100090/24080219/ad0b3b90-0c9a-11e7-81e0-2f096dcb0f45.jpg)|![Render result](https://cloud.githubusercontent.com/assets/10100090/24080225/d58699f2-0c9a-11e7-8cf1-087dd3a81c02.jpg)|
### Gradient :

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

## Transform : 

<dl>
<dt>Close projector : Add a mesh that will surround the light to close the <strong>projector</strong></dt>
<dd>This can be useful to constrain the light in a certain shape and in only one direction</dd>
<dt>Scale X / Y: </dt>
<dd>Scale the <strong>projector</strong> on the X axis (height) or Y axis (width). The scale can't be smaller than the scale of your light if using a panel light. Use the <strong>taper</strong> parameter is this case.</dd>
<dt>Range : </dt>
<dd>Increase or decrease the distant of the <strong>projector</strong> from your light.</dd>
<dt>Taper : </dt>
<dd>Widen or narrow the front of the <strong>projector</strong>.</dd>
</dl>