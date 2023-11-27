# Transferring a costume from one character to another

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/00.png)

Tutorial time!  Today let's give Tita a swimsuit.  In this tutorial, I will use the ED8 modding toolset to take the swimsuit from Elise, and give it to Tita.  This tutorial will teach the basic principles of *weight transfer* as it applies to ED8, and is how you transfer assets from one model to another.

You want to know how to get a model into Blender and through the compilation process in the first place.  Please try [this tutorial](https://github.com/eArmada8/ed8pkg2gltf/wiki/Basic-Modding-Tutorial) at least once, then come back.  Also install the following two plugins: [blender_lock_groups_with_vgmap.py](https://github.com/eArmada8/misc_kiseki/raw/main/vgmaps/blender_lock_groups_with_vgmap.py) and [blender_delete_empty_vertex_groups.py](https://github.com/eArmada8/misc_kiseki/raw/main/vgmaps/blender_delete_empty_vertex_groups.py) (Right Click, Save As)

Please understand that this is an advanced skill and you should already know how to use Blender and make basic modifications; I recommend also learning how to make basic texture modifications although this is not strictly needed.  Also, I highly recommend understanding the basics of skeletal animation and weight transfer, or parts of this tutorial will seem like black magic and troubleshooting will be difficult.  If you've never watched ["3DMigoto Costume Mod Tutorial for Fairy Tail (PC)"](https://www.youtube.com/watch?v=z2nvJzkwHHQ) by Ikaros, watch it.

## Preparing the recipient model
First, [let's get the models we need](https://github.com/eArmada8/ed8pkg2gltf/wiki/Basic-Modding-Tutorial#obtaining-and-decompiling-a-model).  I'm going to get Tita (C_CHR027.pkg) from assets.pka by running extract_pka.py; I will refer to Tita as the recipient model.  Next, I will get Elise's swimsuit (C_CHR043_C65.pkg) from Trails into Reverie, I will refer to this model as the donor model.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/01_01.png)

Put both C_CHR027 and C_CHR043_C65.pkg into a folder with ed8pkg2gltf.py and lib_fmtibvb.py, and run ed8pkg2gltf.py.  It will decompile both models.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/01_02.png)

Let's examine Tita (the recipient model) first.  You can see she has 13 submeshes, and one of them (the shadow) overlaps the rest.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/01_03.png)

Let's figure out which meshes we will delete - basically the entire body.  Mesh 12 is the shadow, so we will keep that (but delete it in Blender).  Meshes 6-11 we will just delete.  Mesh 5, which is the skirt, lapel and hair ribbon - we want to keep just the ribbon.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/01_04.png)

Let's get rid of 6 through 11.  You can just delete the .fmt/.ib/.vb and .uvmap files, but make sure to keep the .material and .vgmap files (in a different folder).  I just stuffed all of them into a backup folder, in case I wanted parts of them later.  (The screenshot shows me also getting rid of 12, but that was an accident; I forgot it was the shadow and I restored it later.)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/01_05.png)

You will want all the .vgmaps available in one place, so if you moved the meshes like I did, copy the .vgmap files into that backup folder.  (Copy, do not move - the original meshes still need those files!)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/01_06.png)

For mesh 5, I'll select and delete the parts I don't need in Blender.  (Make sure to export the buffers after!  File->Export->Raw Buffers)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/01_07.png)

## Copying assets from the donor model

Ok, on to the swimsuit!  Here I have imported all of Elise (the donor model).

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_01.png)

Figure out what you are keeping, and delete the rest.  Here I figured out I am keeping 1, 2 and 8.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_02.png)

IMPORTANT: We are now going to copy over the meshes that we will use (1,2,8), and rename them.  Do not do this in Blender, because Blender will not save all the files you need (.uvmap and .material are not preserved by Blender).  I am renaming polySurface5865_01 to polySurface4820_06, polySurface5865_02 to polySurface4820_07, and polySurface5865_08 to polySurface4820_08.  Rename all 6 files for each mesh (.fmt, .ib, .material, .uvmap, .vb and .vgmap).  (NOTE: If you are an experienced modder and have used other tools with vgmaps, you may be used to vgmaps being discarded at the time of asset repacking.  We are NOT repacking - we will compile a new model, and my tool is designed to read the vgmaps.  That means they can be changed, and they can be copied from other models.  BUT they are still just maps, and the nodes they represent must already exist in the skeleton!)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_03.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_04.png)

Now we need to evaluate the weight groups, to make sure the donor model meshes are compatible with the recipient skeleton.  We will do this for each mesh.  First, in object model, go to Object Data Properties (the upside down green triangle icon) on the side bar, vertex groups, and select Lock groups using VGMap (this is one of the plugins above).  Select all the recipient vgmaps from the backup folder.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_05.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_06.png)

Before scanning for missing groups, go ahead and delete any unneeded groups by going to the same menu and selecting Delete empty (unlocked) vertex groups.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_07.png)

Looking through the list, almost every bone is available from Tita's skeleton, but LeftChest and RightChest are missing.  (Tita's model does not have breast physics.)  We will have to remove those from the swimsuit model.  *(Note: I have a new tutorial on how to preserve physics bones [here](https://github.com/eArmada8/ed8pkg2gltf/wiki/Transferring-a-costume-with-new-physics-bones).)*

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_08.png)

Looking at Elise's skeleton (import the gltf), you can see that the parent of LeftChest and RightChest is Spine2.  (and looking at Tita's skeleton, you can see those bones are absent)  NOTE: Do not edit or work with the meshes in the gltf, you will be wasting your time!  Just use the gltf to see the skeleton!

Elise:

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_09.png)

Tita:

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_10.png)

This is our goal, moving the weight of LeftChest and RightChest to Spine 2.  Then we should be able to safely delete LeftChest and RightChest.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_11.png)

Unlock all the weight groups.  In the sidebar, click Modifier Properties (the wrench icon), then Add Modifier, then Vertex Weight Mix.  Set A to the bone we keep (Spine2), B to the bone we will delete (RightChest), set Vertex Set to VGroup A or B, set Mix Mode to Add.  Repeat for Left Chest.  Apply the modifiers (it is in the drop down menu next to the camera icon).

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_12.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/02_13.png)

Check in weight paint mode to make sure that Spine2 has the weight.  Now it is safe to delete the weight groups.  Delete both groups.

Repeat for each mesh you are transferring.  So I did this 3 times for the swimsuit, necklace and body (all three had LeftChest and RightChest).

## Connecting the recipient and donor meshes

Next, let's connect the body to the head.

First, scale the model, since Elise is taller than Tita.  Select all three meshes (swimsuit, necklace, body).  Object -> Transform -> Scale, then pull the mesh until neck lines up with the head (I use the chin here to make sure I'm accurate).  Then apply your changes (Object -> Apply -> Scale).

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_01.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_02.png)

Tita's face has overlap with the neck, so here you can see I'm deleting part of Tita's mesh 3 that I do not need.  (Do not forget to export your modifications to mesh 3!  I forgot, and my first draft had 2 necks.)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_03.png)

Now I will move the vertices from mesh 8 (body, including neck) so that they are at the same place as mesh 3 (head, including face).  Be sure to turn on Snap To Vertex.  Move the vertices at the edge of mesh 8 to connect to mesh 3.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_04.png)

We will now duplicate the vertex weights from the donor head mesh (3) to the recipient neck mesh (8).  If the vertices at head and the neck have differing weights, then they will move separately when the model is animated (since the weights tell the GPU how much to move each vertex when the skeleton is posed).  Thus, the head and neck will come apart, which we definitely do not want.

There is more than one way to do this - this is the fastest way I have found.  I am going to make all the changes to the neck, since that is the donor.  I will not be changing the head.

We need the head to be temporarily part of the neck / body mesh.  Duplicate the head (Object Mode -> Object Menu -> Duplicate Objects, or Shift-D).  It will be moveable when you duplicate, move it upward a little to keep it away from the neck and then left-click to apply.  Hide the original head.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_05.png)

Click on the head (in the layout, not in the outliner), then ctrl-click on the neck.  The head should be outlined in red, the neck in orange.  Join the meshes.  (Object Mode -> Object Menu -> Join, or Ctrl-J).  Be sure you joined the head to the neck, and *not* the neck to the head!  (Order matters!)  In the outliner, only the name of the neck/body mesh should remain, *not* the name of the duplicated head.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_06.png)

Go into Edit mode, then vertex select mode.  Here I selected a vertex, and I can see the vertex weights are Head 0.180003 and ago 0.819997.  That means this vertex will move 18% from the influence of the Head bone, and 82% from the influence of the ago bone.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_07.png)

Ctrl-click on the vertex that it *should* match on the head.  Notice that this vertex has 0.183246 on head and 0.816754 on ago.  Very close, but different enough that the head will disconnect from the neck in animation!  Press the Copy button, right below the weight values (next to Normalize).  When you Ctrl-click on vertices, it selects multiple vertices.  When you press copy, the weights of the most recent vertex are copied to all the others selected.  Note that this does not work when the two objects are separate meshes for some reason, even if they are being edited together.  You have to duplicate the head!)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_08.png)

Sometimes when you select a vertex, you'll notice that not all the edges running to that vertex light up (see the red arrow pointing at the edge that is not lit up).  That means there are two or more vertices in the same location.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_09.png)

Go into X-Ray mode (Alt Z), and use Circle Select (Press C) to select all the vertices at the same time.  (Notice in the picture below, now that edge on the right is lit up.)  Ctrl-click on the upper vertex, and copy the weights.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_10.png)

Sometimes you might notice that there is a missing group, such as on this vertex that is 100% Head while the upper vertex is a mix of Head and ago.  Select the lower vertex that you want to add a group to, select ago from the group list on the right, and press Assign.  Now you can copy the weights correctly!

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_11.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_12.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_13.png)

Other times you might find a group that should not be there.  In this case, select the lower vertex, and press the X next to the weight group you want to get rid of.  Again, you should now be able to copy the weights correctly.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_14.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_15.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_16.png)

Finally, when you are done, delete the duplicate head.  You don't want that in the final model.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_17.png)

## Copying materials from the donor model (textures and shaders)

Be sure to read my detailed discussion on materials [here](https://github.com/eArmada8/ed8pkg2gltf/wiki/Modifying-materials-(textures-and-shaders)).

Now we need to edit the metadata and assign the materials.  First, open up the material files in the recipient mesh, and make a list of the materials you will keep and those you will delete.  For example, mesh 0 from Tita is "new_face2_collada", which you can see when you open polySurface4820_00.material.  Also open the material files from the donor meshes to see what you will be adding.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/04_01.png)

This is my final list:

```
Keep:
    "material": "new_face2_collada"
    "material": "chr027_kami01_collada"
    "material": "new_faceparts_collada"
    "material": "new_face_collada"
    "material": "new_eyes_collada"
    "material": "chr027_uwagi_collada"
    "material": "kage01"

Delete:
    "material": "chr027_zubon_collada"
    "material": "chr027_hada01"
    "material": "chr027_kinzoku_collada"
    "material": "chr027_renzu"
    "material": "chr027_haori_collada"
    "material": "chr027_monyou"

Add:
    "material": "chr043_mizugi"
    "material": "chr043_mizugi1"
    "material": "chr043_hada"
```

Open up metadata.json in your recipient folder (Tita folder, C_CHR027).  Remove the unneeded sections.  You can see I've highlighted them here (they are collapsed).  I am using Notepad++, but if you are new to editing JSON, I HIGHLY recommend using a dedicated JSON editor like jsoneditoronline.org.  If you mess up even a single comma or bracket, python will reject your JSON and your build will fail!

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/04_02.png)

Paste in the new materials from the donor model.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/04_03.png)

Each material comes with 2 shaders and a number of textures.  Copy those from the donor to the recipient.  For example, chr043_mizugi uses ed8_chr.fx#1CF5534294A8B908C228317E7652D936, so copy that file from Elise's build folder (C_CHR043_C65\C_CHR043_C65) to Tita's build folder (C_CHR027\C_CHR027).  Note that shaders are NOT in the shaders folder!  (that folder is for a special dummy shader used by the compiler, not for the real shaders)  Also copy the textures.

Note if you are going to modify any textures, they need to have new unique names, or CS4 will pull the original texture from assets.pka.  I changed the swimsuit color to match Tita's eyes, so I renamed chr043_c65_03_conv.dds to swimsuit_blue.dds as you can see in the image above.

## Building the model

Make sure you have the compiler files in your folder, and run build_collada.py, then run RunMe.bat.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/05_01.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/05_02.png)

Test your new package.  If all went well, you have a new mod!

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/05_03.png)

## Making a DLC package

Since this is a new costume for Tita, it would be nice to have it as an installable DLC package so that we do not have to replace an existing costume to use it.
Note that the steps here work for CS3, CS4 and Trails into Reverie, but only if a costume menu exists for the character.  So while I could make a DLC package for Tita in CS3, it would be useless since she does not appear in the costume menu.
Also note, inevitably mods will start to conflict with each other if ID numbers overlap.  That is a disadvantage of this method, so mod authors should be prepared to change their mods if those mods conflict with popular mods.

First, download [my DLC table tools package here](https://github.com/eArmada8/ed8pkg2gltf/raw/main/doc/transfer_tutorial_img/dlc_tables_v1.0.2.zip).  It is also at https://github.com/eArmada8/misc_kiseki/tree/main/dlc_tables

To make a DLC, we will need to recreate this folder structure:

```
Trails into Reverie
+---data
    +---dlc
        +---asset
        ¦   +---D3D11
        ¦           C_CHR027_C65.pkg
        +---chr
        ¦   +---chr
        ¦       +---chr027_c65
        ¦               chr027_c65.inf
        +---text
            +---0018
                +---dat_en
                        t_attach.tbl
                        t_dlc.tbl
                        t_item.tbl
```

First, the .pkg itself must be factored for DLC.

*Please learn to do these steps by following the tutorial at least once.*  However, once you are comfortable with these steps and how to troubleshoot them, try out the [TrailsDLCRenamer](https://github.com/SheLikesCloth/TrailsDLCRename) by [github.com/SheLikesCloth](https://github.com/SheLikesCloth/) - it automates renaming the build folder, editing the metadata, editing assets_D3D11.xml, the cluster path!

Optional:  Tita's original C_CHR027.pkg has one image that is BC1 instead of BC7 - which means it must be converted to BC7 or be flipped upside down before compiling.  This was not an issue before, since the game will preferentially pull the image from assets.pka to improve performance, so we were not getting the upside down texture.  Since we are preparing a proper dlc though, let's fix that.  Open chr/images/chr027_eyes_a.dds in Paint.NET or GIMP, and save as BC7 UNORM, overwriting the original.

Let's convert the .pkg to DLC.  I'm going to rename the PKG to C_CHR027_C65 since that doesn't exist (and all the other C65's are swimsuits).  Rename the build folder from C_CHR027 to C_CHR027_C65.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_01.png)

Edit metadata.json.  Change the name to "chr027_c65" and the pkg_name to "C_CHR027_C65".

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_02.png)

Edit C_CHR027_C65/asset_D3D11.xml.  Change the asset symbol to "C_CHR027_C65" and the cluster path of the .dae.phyre to "data/D3D11/dlc/chr/chr/chr027_c65/chr027_c65.dae.phyre". (Be sure to get the path correct!  Notice how the directory, minus the D3D11, matches the location of .inf file in the folder tree above.)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_03.png)

Run build_collada.py, then run RunMe.bat, as before.  Now you should get a C_CHR027_C65.pkg.  That file goes into {Reverie}/data/dlc/asset/D3D11.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_04.png)

The next file in the tree is {Reverie}/data/dlc/chr/chr/chr027_c65/chr027_c65.inf.  I just copied chr027.inf from {Reverie}/data/chr/chr/chr027 and renamed it.

Finally, you need the three tables in the text folder, t_attach.tbl, t_dlc.tbl and t_item.tbl.  You will also need a unique DLC IDs and a unique item ID.

Copy dlc_id_checker.py and item_id_checker.py into your Trails into Reverie folder (the root folder with the bin and data folders in it).  Run dlc_id_checker.py, and pick a number that is not in use and close to the range of numbers there.  The easiest is to pick something slightly above the upper number.  (Here you see I've picked the number 18, because I know it works on my install.)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_05.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_06.png)

Repeat with item_id_checker.py, grabbing enough ID numbers for all your items.  Since this package will only have a single item (the swimsuit), I only need one unique ID.  I ended up with 3888 (when I did this with CS4, for Reverie I used 4810 I believe).  (Note that you cannot just use a crazy high number, the game will refuse to accept it.  I tried 8000 and it ignored my item.)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_07.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_08.png)

Now put C_CHR027_C65.pkg in a folder with make_dlc_tbls.py and the .csv files.  Run make_dlc_tbls.py.  It will ask you a bunch of questions.  For which game, answer "5" for Reverie (again, screenshot shows a different game).  When it asks item type, answer "193" for costume (or just press enter).

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_09.png)

It will generate the .tbl files.  Notice that it also generates a bunch of .json files, saving all your answers.  That way, the next time you run the script, it will make the .tbl files without asking for any input.  If you want to change any of your answers, edit the .json files in a text editor such as Notepad, or a JSON editor such as https://jsoneditoronline.org/

Put the .dat files in {Reverie}/data/dlc/0018/dat_en.  (Note that the numbered folder is the same as the DLC ID, with leading zeros so that it is always 4 digits.  Note that CS3 and CS4 have slightly different structures compared to Reverie, just look in the existing folders to see examples.  If there are multiple dat folders like dat/dat_en/dat_fr, just copy the same dat files into all the folders.)

Test your DLC.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_10.png)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/06_11.png)

Congrats!  You now have your own custom DLC!