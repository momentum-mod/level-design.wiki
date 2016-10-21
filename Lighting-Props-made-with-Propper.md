This page lays out the process by which you can bake lightmaps onto props in Counter Strike Source or any other Source 2013 based game. The reason this is useful is to increase the fidelity of generated models to make them a more viable option for mappers. The main audience for this article are surf mappers who use propper to convert world brushes into models. Using this process you will be able to fix the propper models to be able to support lightmapping without doing any manual uv unwrapping. 

This lays out only what I did to achieve the goal, there are many different ways to achieve the same results. Take what you can from this and use it to your own advantage.

The reason propper models fail to when being lit is because propper relies on texture tiling when creating uv islands. This means the each of the islands are all separated and outside the actual texture region. In addition, propper will compile multiple materials into the model. This is impossible to lightmap since the only one texture is made while baking lightmaps. What we need to do is combine all of the textures into one such that each uv island is inside the texture region. There is a way to do this using Blender by: decompiling, baking a uv texture, and then recompiling. The tools you will need and ones that are suggested are:

1. [Propper](https://developer.valvesoftware.com/wiki/Propper) (generating models)
2. [Blender](https://www.blender.org/) (fixing uvs)
3. [Blender source tools](https://developer.valvesoftware.com/wiki/Blender_Source_Tools)
4. [Crowbar](https://developer.valvesoftware.com/wiki/Crowbar) (decompiling/compiling)
5. [vtfedit](https://developer.valvesoftware.com/wiki/VTFEdit) (vmt creation)

### Step 0

If you have the source files from propper you can skip this step. The files you need are *_ref.smd *_phys.smd and the *.qc file for the models you are fixing.

#### Make sure you select the option for disabling normal mapping in propper_model options.

Open up Crowbar and make sure you are one the decompiling tab. Once there, click the browse button upper right to pick the model you want to fix. Leave the other options the way they are and click the "decompile MDL file" button on the bottom left. You should now see some files in the "decompile 0.24" subfolder in the folder where your original compiled model was.

![](https://dl.dropboxusercontent.com/u/17419604/crowbar.png)

**UPDATE**: I forgot to include an important stage out of step 5. You have to actually apply the material to the model for the baked texture to work. If you had trouble getting this to work until now, this might be why.

### Step 1

Open up Blender, and go to File > Import > Source Engine. Select the *_ref.smd or *_reference.smd file in the subfolder or from propper source folder and import it. Go into edit mode and select all, open the image viewer and you should see the uv islands. You will probably get something ugly like this:

![](https://dl.dropboxusercontent.com/u/17419604/uvs.png)

Notice how the uv islands are outside the texture region, this is what we want to correct:

![](https://dl.dropboxusercontent.com/u/17419604/uvs2.png)

We will replace these uvs with ones that are inside the texture region and we will replace the texture(s) with one that combines the textures and old uvs.

### Step 2

We need to get the textures used for the model in order to bake them into a single lightmappable texture. First go to the materials tab in the properties window and mark down the name(s). We will need to use vtfedit to save image format versions of those textures. If the textures you used where a stock part of the game you are mapping for, you will need to use gcfscape to extract them. In vtfedit, open the vtf file you need to export. Export it any where you want.

![](https://dl.dropboxusercontent.com/u/17419604/export.png)

### Step 3

Now, in the materials tab in the properties window, select each of the materials and add the texture you extracted. To do this, select the material and go to the textures tab in the properties window. Click the "+ New" button, then open the texture you extracted for the material.

![](https://dl.dropboxusercontent.com/u/17419604/texure.png)

### Step 4

Next, while in edit mode, go the the Data section in the properties window. Add a uv map and name it something.

![](https://dl.dropboxusercontent.com/u/17419604/adduv.png)

Now in the edit window, go to Mesh > UV Unwrap > Smart Unwrap Project. Your uv map should look something like this:

![](https://dl.dropboxusercontent.com/u/17419604/unwrap.png)

The textures on your model will look a little weird right now but they will be fixed in the next step.

Now, in the image editor window, click the "New" button to create a blank image. Name it something and pick the size you want. The size you choose is important since it will determine the end quality of the texture, higher size is better quality but higher file size.

![](https://dl.dropboxusercontent.com/u/17419604/add_new.png)

You should now see a black background behind your uv islands.

### Step 5

Now select all of the uv islands and keep them selected for this step. Go to the properties window and to the render tab. Open the bake section and change the mode to textures. Click bake and you should see the textures being baked onto the new image you created. Notice that the textures are all lined up like they should be.

![](https://dl.dropboxusercontent.com/u/17419604/bake.png)

![](https://dl.dropboxusercontent.com/u/17419604/baked.png)

Now go to Image > Save as image in the image editor window and save the baked image somewhere. Add a new material and name it something good, like the name of the model. This This will become the name of your vmt file. **Now change to edit mode and select the model, click the "assign" button the material tab while you have the new material selected**. At this point, you can optionally add a texture to the material that is the image you saved previously to see that everything is working fine. If your texture is completely black, check the "shadeless" box in the materials tab. 

![](https://dl.dropboxusercontent.com/u/17419604/mat.png)

### Step 6

In the scene tab of the properties window, go to the Source Engine Export section. Specify the folder you decompiled your model to and also specify the bin folder for the game you are mapping for in the Engine Path box. Click the Export button and choose the model. 

![](https://dl.dropboxusercontent.com/u/17419604/bst.png)

### Step 7

Now go back to Crowbar and switch to the compile tab. Select the .qc file that was generated during decompilation. Click compile. If you know how, you could change the name in the .qc file so you don't overwrite the old model.

![](https://dl.dropboxusercontent.com/u/17419604/qc.png)

### Step 8

Finally, import your baked texture and save it to the materials/models folder where the materials for the propper model where saved. Create a vmt file for the texture and name the same as the material your chose in Blender.

![](https://dl.dropboxusercontent.com/u/17419604/final.png)

At this point you should be ready to go. Load up hammer and place your prop_static, enable lightmapping on the prop by selecting yes in the dropdown next to "Generate and use lightmaps". Set the size of the lightmap texture that will be generated, there is a trade off here too, bigger size means bigger file but more quality. Run with -StaticPropLighting in vrad options and the model should have lightmaps baked into it.

![](https://dl.dropboxusercontent.com/u/17419604/staticproplighting.png)

You should get decent results off the bat, with some lights to tweak what it looks like you will have nicely lit props.

![](https://dl.dropboxusercontent.com/u/17419604/beforeafter.jpg)

