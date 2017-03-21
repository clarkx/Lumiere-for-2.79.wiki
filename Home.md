# <strong><b>_Lumiere_</b></strong>
## Interactive Lighting add-on for Blender cycles.
(Preview : https://www.youtube.com/watch?v=ZF3Xf5lxZOk&list=PLG2jIUa3pBt5XRYJjSi6UA5PWUitH2Rud)
****

## Installation :
- Click on the script "Lumiere_beta.py",
- Click on the "RAW" button to see the script in your web browser,
- Right Click "Save as...", to save the script with the ".py" extension on your computer (ie: "Lumiere_beta.py")
- In the blender preferences, click on the "Add-ons" tab then on "Install from file..." to open the file browser,
- Select the file you just have saved "Lumiere_beta.py" to finish the installation.
- Enable the add-on in the preferences
- A new tab "Lumiere" should appear.
****

## What is <strong><b>_Lumiere_</b></strong>.
<strong><b>_Lumiere_</b></strong> is an interactive lighting setup. But at the contrary as over add-on, <strong><b>_Lumiere_</b></strong> will position your light based on its reflection from where you click on your model. The interactive part mean that you will not have to deal with the nodes, they will be created automatically, and all the options will be at your disposal in the UI panel.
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
<dd>For all this lights, the contribution of the <strong>projector</strong> will gives you the ability to project a texture, diffuse or smooth your light to mimic a real softbox or obtain a particular reflection.</dd>

<dt>But <b>Lumiere</b> can also manage :</dt>
<ul>
<li>Sky background</li>
<li>Environment background (HDRI)</li>
</ul>
<dd>Like for the lights, the background environments can be control and manage interactively using the reflection.</dd>

## Create your first light :
<dl>
<dd>From the list in the upper part of the panel, select the type of the light you want to add in your scene, then click on <strong>"New"</strong>.</dd>
</dl>

![List of the lights](https://cloud.githubusercontent.com/assets/10100090/23961786/52057472-09ac-11e7-924d-b59b9aaaa2e9.png)

> But... Where is my light ? Nothing happened !

<dl>
<dd>Nothing happened, because you have to tell <strong><b><i>Lumiere</i></b></strong> where to position your new light. The 3DView corresponding to your panel will be framed in red (default color of the HUD : can be change in the preferences). This mean that this 3DView will be your interactive window to use with <strong><b><i>Lumiere</i></b></strong>.</dd>
<dd>In your interactive window, use <strong>"CTRL + Left Click"</strong> on a object to add your light. Your light will be created and positioned automatically based on the reflection from your 3DView angle and the targeted object. The light will be automatically parented to the targeted object.</dd>
<dd>You are now in interactive mode. To exit from the interactive mode, use <strong>"Right Click"</strong> or <strong>"Escape"</strong>.</dd>
<dd>In the <strong><b><i>Lumiere</i></b></strong> add-on panel, you will see a new box with some standard informations :</dd>

![](https://cloud.githubusercontent.com/assets/10100090/23963835/d6e949ec-09b2-11e7-9035-d2b2b984bfae.png)

#### Interactive mode : ![interactive_mode](https://cloud.githubusercontent.com/assets/10100090/12847889/c100eac0-cc16-11e5-8b45-62334a23d06f.png) 

<dd>Click on this icon to start the interactive mode, this will select your light and let you control it in the interactive window.</dd>

<dt>"Left mouse button" : </dt>
    <dd>Align the light with the reflection or the normal of the target object (see <strong>"N"</strong> option).</dd>

![Interactive mode](https://cloud.githubusercontent.com/assets/10100090/23964942/967d958a-09b6-11e7-9f23-82b6d18f5be0.gif)


<dd>In the interactive window, you can use some modal options using this keys (can be change in the preferences) :</dd>


<ul>
<li><strong>"CTRL + LMB"</strong> : Create a new light.</li>

<li><strong>"ALT + Mouse move"</strong> : Range of the light from the targeted object.</li>

<li><strong>"E"</strong> : Energy of the light.</li>

<li><strong>"N"</strong> : Alternate the computed angle from the <strong>View</strong> to the <strong>Normal</strong> of a face of the object(try on a plane object to see the difference).</li>

<li><strong>"F"</strong> : Alternate the falloff types (<strong>Quadratic</strong>, <strong>Linear</strong>, <strong>Constant</strong>)</li>

<li><strong>"R"</strong> : Rotate the light on the <strong>Z</strong> axis</li>

<li><strong>"RR"</strong> : Rotate the light on the <strong>Y</strong> axis</li>

<li><strong>"RRR"</strong> : Rotate the light on the <strong>X</strong> axis</li>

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
<dd>Click on this icon to show only this light. The others lights will be hidden, their icon will be change like this : <img src="https://cloud.githubusercontent.com/assets/10100090/23966959/7ffd2f58-09bd-11e7-85ac-5744ea4440b9.jpg" alt="Ghost mode on">. Click again to make them all visible.</dd>
</dl>


![ghost mode](https://cloud.githubusercontent.com/assets/10100090/23966741/ce9105aa-09bc-11e7-99bd-6fce5ce1b8c7.gif)

#### Hide light : ![visible light](https://cloud.githubusercontent.com/assets/10100090/23972455/12fd414e-09d2-11e7-93de-89800f0564fb.jpg)

<dl>
<dd>Click on this icon to hide the light from the scene. The icon will change : <img src="https://cloud.githubusercontent.com/assets/10100090/23972457/15443eee-09d2-11e7-8747-c75c113bf6ac.jpg" alt="Hide light">. Click again on it to make the light visible.</dd>
</dl>

#### Remove light : ![Remove light](https://cloud.githubusercontent.com/assets/10100090/24017250/8203f85e-0a8f-11e7-9e6d-e6b482e0913c.jpg)

<dl>
<dd>This icon will appear only on the selected light. It will help you to remove quickly a light from the scene. You can do it using <strong>"X"</strong> or <strong>"Delete"</strong> but it can be painful because a light will be constructed with at least 2 objects : The <strong>light</strong> and an <strong>empty</strong>. And if you add a projector, you can have 4 objects : The <strong>light</strong>, an <strong>empty</strong>, the <strong>back projector</strong> and the <strong>front projector</strong>. Using the icon will delete everything in one click.</dd>
</dl>


![Light construction](https://cloud.githubusercontent.com/assets/10100090/24018761/8b9280d8-0a95-11e7-8a6b-5a381d6b6e46.gif)
