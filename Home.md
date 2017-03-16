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


#### Target :
Allow you to control the light only with this object
![target](https://cloud.githubusercontent.com/assets/10100090/12847216/f8b8708c-cc11-11e5-9eef-ffd09ea77705.gif)

#### Light settings :
**MIS** : Multiple Importance Sampling - Reduce noise

**Shadows** : Only for lamp - cast shadows or not

**Diff** : Diffuse reflection rays

**Spec** : Specular reflection rays

![surface_settings](https://cloud.githubusercontent.com/assets/10100090/12847186/c49a66de-cc11-11e5-91cf-935706d09447.gif)

#### Light Falloff :
Use the **Quadratic**, **Linear** or **Constant** falloff
![falloff](https://cloud.githubusercontent.com/assets/10100090/12847374/244c7850-cc13-11e5-80d7-6cb41a01c6cb.gif)

#### Smooth :
Soften the light falloff 
![smooth_falloff](https://cloud.githubusercontent.com/assets/10100090/12847369/1987651a-cc13-11e5-851f-df5671225fcc.gif)

### Controls :
>By default :
> - the light will be place at 0,5 blender unit from your object
> - the angle of the light is compute by using the view3D

#### Blender lamps : 
> (**"HEMI"** is not supported)

"Point", "Sun": **"S"** to change the softness of the shadow 

"Spot" : **"S"** to change the softness of the shadow // **"Z"** : Change the spot blend // **"X"** : Change the spot size
![spot_lamp](https://cloud.githubusercontent.com/assets/10100090/12847150/8661f8e6-cc11-11e5-958c-c747f5d324f5.gif)

"Area" : **"S"** to scale the light on the XY axis // **"X"** : scale the light on the X axis // **"Z"** : scale on the Y axis
![area_lamp](https://cloud.githubusercontent.com/assets/10100090/12847078/2cadd996-cc11-11e5-80ae-f95a36ada200.gif)

"Sky" : **"S"** to change the softness of the shadow // The view angle will automatically change the light color
![sky](https://cloud.githubusercontent.com/assets/10100090/12847125/641cd83c-cc11-11e5-812f-d49277f14798.gif)

#### Panel light :

**"Z"** : scale on the Y axis

**"S"** : scale the light on the XY axis

**"X"** : scale the light on the X axis

**"Page UP"** : Add a side to the shape
![add_shape](https://cloud.githubusercontent.com/assets/10100090/12847072/2737a776-cc11-11e5-96d8-88ce0a79b26a.gif)

**"Page DOWN"** : Delete a side to the shape
![less_shape](https://cloud.githubusercontent.com/assets/10100090/12847121/62a2165c-cc11-11e5-981b-cc73516eb048.gif)

#### Gradient :

**"+"** : Add a color stop to the coloramp

**"-"** : Delete a color stop to the coloramp

Gradient Types: 
![gradient_types](https://cloud.githubusercontent.com/assets/10100090/12847101/48792b12-cc11-11e5-9a0d-07988464fead.gif)

Interpolation : Change the blending of the colors
![gradient_interpolation](https://cloud.githubusercontent.com/assets/10100090/12847100/46aabd8c-cc11-11e5-8fb7-e5e69574c3e5.gif)

#### Texture :
Add a diffuse color texture to your light (only panel light)
![hdri_texture](https://cloud.githubusercontent.com/assets/10100090/12847112/598f4da0-cc11-11e5-851d-d34c13d54da7.gif)

#### Gid shape :

**"Z"** : scale the row on the Y axis

**"S"** : scale the light on the XY axis

**"X"** : scale the column on the X axis

**"SHIFT + Z"** : scale the gap between the rows on the Y axis // **"SHIFT + X"** : scale the gap between the columns on the X axis

**"UP Arrow"** : Add a row to the grid // **"DOWN Arrow"** : Delete a row to the grid

**"RIGHT Arrow"** : Add a column to the grid // **"LEFT Arrow"** : Delete a column to the grid
![grid](https://cloud.githubusercontent.com/assets/10100090/12847103/4c457ae8-cc11-11e5-8b02-e4e514f9a57f.gif)
