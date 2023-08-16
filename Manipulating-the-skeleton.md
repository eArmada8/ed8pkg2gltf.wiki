# Manipulating the skeleton

Here is a basic tutorial on how to get the skeleton into and out of Blender for folks who need to modify the skeleton (adding, moving, deleting bones) or weight paint.  *WARNING:* Please note that modifying the skeletons necessitates making new animations for the model.  ***99% of modders should completely ignore this tutorial - the 1% who need this know who you are.***

## Modifying a skeleton in Blender

1. [Obtain your model](https://github.com/eArmada8/ed8pkg2gltf/wiki/Basic-Modding-Tutorial#basic-setup).  Place your .pkg file in a folder with ed8pkg2gltf.py (and lib_fmtibvb.py).  Run ed8pkg2gltf.py and it will decompile the model into a folder with the same name as the .pkg (C_CHR005_C00 in my case) with meshes, textures and metadata.  It will also create a .gltf file in that folder (chr005_c00.gltf in my case).

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/01.png)

2. Open the .gltf file in [Noesis](https://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91) by Rich Whitehouse.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/02.png)

3. Export the model to FBX.  (Blender will butcher the skeleton if you use gltf.)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/03.png)

4. Import FBX into Blender.  Use default settings.  Make sure “Ignore Leaf Bones,” “Force Connect Children” and “Automatic Bone Orientation” are turned off, or Blender will modify the skeleton.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/04.png)

5. The skeleton is now in Blender, ready to modify.  It will seem like the model is missing, but it is just very very tiny (0.01x scale).  Do not set scale to 1x!  Just zoom in instead.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/05.png)

6. When you are done editing the skeleton, export with FBX.  Use default settings, EXCEPT uncheck “Add Leaf Bones.”

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/06.png)

7. Open the new FBX file in Noesis, and export as gltf.  Note in my screenshot I saved the blender fbx as untitled.fbx, and noesis exported my new gltf as untitledout.gltf.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/07.png)

8. Prep the directory for compile (add build_collada.py, extract_from_gltf.py, lib_fmtibvb.py, replace_shader_references.py and write_pkg.py in the folder with metadata.json, in my case D:\Emma\C_CHR005_C00 as you can see above).  Add the compiler files from WorkFolder.zip.

9. Run extract_from_gltf.py.  It will create a folder for each .gltf.  Ignore the folder that was created for the original gltf, we want the folder with the modified skeleton.  (In my case, the original gltf was chr005_c00.gltf so there is a chr005_c00 folder which I deleted, and the folder I want is the untitledout folder.)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/08.png)

10. Inside the untitledout folder there is a metadata.json.  You only want the hierarchy section.  Copy that section.  (In the screenshot I have collapsed the sections so you can see above and below)

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/09.png)

11. Paste that section into the true metadata.json (in my case D:\Emma\C_CHR005_C00\metadata.json), replacing the original hierarchy.
Run build_collada.py, followed by RunMe.bat, as usual.  If all went well, you should have a working model!

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/10.png)

Please note that Noesis does not accurately handle the uv maps when converting from fbx to gltf for some reason, as of v4.466.  Therefore the skeleton is accurate but the meshes are not.  If you want to use the meshes from your fbx, export as gltf from Blender instead, and run extract_from_gltf.py on that gltf to get the meshes.  As noted above, Blender does not accurately export the skeleton, so you can use the meshes but not the skeleton.  Which means, yes, if you need both, you need to export twice, once as fbx and once as gltf.

## Weight painting

If you need to weight-paint or otherwise actually use the skeleton, import into Blender with gltf.  The bone orientations are a mess in Blender if you import with fbx, as you can see:

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/skeleton_tutorial_img/11.png)

However, there is no way to get the skeleton on the right out of Blender because Blender irreversibly modifies the skeleton upon glTF import.