# Manipulating the skeleton

Here is a basic tutorial on how to get the skeleton into and out of Blender for folks who want to preview how meshes change with animation, and for those need to modify the skeleton (adding, moving, deleting bones) or weight paint.  This tutorial assumes you have properly [setup the toolset](https://github.com/eArmada8/ed8pkg2gltf/wiki/Basic-Modding-Tutorial#basic-setup).  I also briefly discuss locators (used for weapons, hats, and other models that attach to the character model) at the bottom.

## Skeletal rigging and weight painting

For weight painting, you will want to rig your meshes to the skeleton.  *We will ***not*** be using the actual meshes in the glTF file because they cannot be exported.*

1. [Obtain and decompile your model](https://github.com/eArmada8/ed8pkg2gltf/wiki/Basic-Modding-Tutorial#obtaining-and-decompiling-a-model).  I will be decompiling Juna's Thors Uniform (C_CHR011.pkg).

1. Open the glTF file (chr011.gltf). (File menu -> Import -> glTF (.glb + .gltf))  You can hide or delete the glTF meshes, they cannot be exported.  I generally just delete them.  I also hide the joints, so you can clearly see the bones and mesh.

2. Load your meshes into Blender. (File menu -> Import -> 3DMigoto raw buffers (.vb + .ib)) The meshes are in {Work Folder}/meshes/.  These are the meshes you can make changes to.

3. Select all your meshes (in the list on the upper right, click the top one, then shift-click the bottom one).  Then SHIFT-click on one of the bones (in the scene, NOT on the list).  You should see the meshes outlined in red, and the skeleton outlined in orange.  Press Ctrl-P to parent, and select "Armature Deform."  Do NOT pick any of the "With..." options. 

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/00.png)

The model is rigged!  You can now do what you need to do. 

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/00a.png)

## Modifying a skeleton in Blender

*WARNING:* Please note that modifying the skeletons necessitates making new animations for the model.  ***99% of modders should completely ignore this tutorial - for the 1% who need this: you know who you are.***

1. [Obtain your model](https://github.com/eArmada8/ed8pkg2gltf/wiki/Basic-Modding-Tutorial#basic-setup).  Place your .pkg file in a folder with ed8pkg2gltf.py (and lib_fmtibvb.py).  Run ed8pkg2gltf.py and it will decompile the model into a folder with the same name as the .pkg (C_CHR005_C00 in my case) with meshes, textures and metadata.  It will also create a .gltf file in that folder (chr005_c00.gltf in my case).

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/01.png)

2. Open the .gltf file in [Noesis](https://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91) by Rich Whitehouse.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/02.png)

3. Export the model to FBX.  (Blender will butcher the skeleton if you use glTF.)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/03.png)

4. Import FBX into Blender.  Use default settings.  Make sure “Ignore Leaf Bones,” “Force Connect Children” and “Automatic Bone Orientation” are turned off, or Blender will modify the skeleton.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/04.png)

5. The skeleton is now in Blender, ready to modify.  It will seem like the model is missing, but it is just very very tiny (0.01x scale).  Do not set scale to 1x!  Just zoom in instead.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/05.png)

6. When you are done editing the skeleton, export with FBX.  Use default settings, EXCEPT uncheck “Add Leaf Bones.”

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/06.png)

7. Open the new FBX file in Noesis, and export as gltf.  Note in my screenshot I saved the Blender FBX as untitled.fbx, and Noesis exported my new gltf as untitledout.gltf.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/07.png)

8. Prep the directory for compile (add build_collada.py, extract_from_gltf.py, lib_fmtibvb.py, replace_shader_references.py and write_pkg.py in the folder with metadata.json, in my case D:\Emma\C_CHR005_C00 as you can see above).  Add the compiler files from WorkFolder.zip.

9. Run extract_from_gltf.py.  It will create a folder for each .gltf.  Ignore the folder that was created for the original gltf, we want the folder with the modified skeleton.  (In my case, the original glTF was chr005_c00.gltf so there is a chr005_c00 folder which I deleted, and the folder I want is the untitledout folder.)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/08.png)

10. Inside the untitledout folder there is a metadata.json.  You only want the hierarchy section.  Copy that section.  (In the screenshot I have collapsed the sections so you can see above and below)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/09.png)

11. Paste that section into the true metadata.json (in my case D:\Emma\C_CHR005_C00\metadata.json), replacing the original hierarchy.
Run build_collada.py, followed by RunMe.bat, as usual.  If all went well, you should have a working model!

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/10.png)

Please note that Noesis does not accurately handle the uv maps when converting from FBX to glTF for some reason, as of v4.466.  Therefore the skeleton is accurate but the meshes are not.  If you want to use the meshes from your FBX, export as glTF from Blender instead, and run extract_from_gltf.py on that glTF to get the meshes.  As noted above, Blender does not accurately export the skeleton, so you can use the meshes but not the skeleton.  Which means, yes, if you need both, you need to export twice, once as FBX and once as glTF.

## Note about weight-painting vs modifying the skeleton

If you need to weight-paint or otherwise actually use the skeleton, import into Blender with glTF.  The bone orientations are a mess in Blender if you import with fbx, as you can see:

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/11.png)

However, there is no way to get the skeleton on the right out of Blender because Blender irreversibly modifies the skeleton upon glTF import.

## About Locators

Models can be "attached" to other models (e.g. weapons, hats and ride-alongs).  These are attached to character models at skeletal nodes known as *locators.*

For example Ash's badge is not part of his model (C_CHR012.pkg).  It is a separate .pkg entirely.

It attaches to his model at a node called "Badge Point" - this is known as a locator.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/12.png)

You can see the connector here in chr012.inf:

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/13.png)

Specific nodes are defined as locators for the models in the metadata.json:

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/14.png)

And, you can see, when I delete the locator (by deleting the highlighted line from the metadata), the badge is gone.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/15.png)

To be clear, I have not deleted the node.  I simply told the compiler not to use it as a locator. 