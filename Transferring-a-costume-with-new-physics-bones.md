# Transferring a costume with new physics bones

[In my previous tutorial](https://github.com/eArmada8/ed8pkg2gltf/wiki/Transferring-a-costume-from-one-character-to-another), we transferred a costume from one character to another, and we removed the extra bones that were not available on that model.  Specifically, I removed LeftChest and RightChest from Tita's swimsuit, since Tita's model does not have chest physics.  But what if we wanted to preserve those physics?  *We can!*

So today we are going to explore an alternate way to port a costume, where we move parts of the skeleton from one character to another.  It is expected that you have already done [the previous tutorial](https://github.com/eArmada8/ed8pkg2gltf/wiki/Transferring-a-costume-from-one-character-to-another).

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_01.png)

*Towa has lost a friendly bet to Rean, and today she must do all her teaching in a student uniform.*

## Identifying bones

To my knowledge, most of the bones of a skeleton are used exclusively by the animators, and if those bones are not present on the recipient model, then we are out of luck.  Luckily, many of the bones are primarily manipulated by the *physics system* instead.  These bones (like the skirt bones, hair bones, chest bones, etc), are capable of moving subtly by themselves, which means that preserving them does preserve some of their natural motion with gravity and the wind.  They also tend to either not have children, or their children are also physics bones, which makes porting them very easy.

To demonstrate this, I will give Towa a skirt with physics.  I will be using Towa (C_CHR041.pkg) as a recipient, and Altina (C_CHR015.pkg) as a donor.

To start, [prepare the recipient model](https://github.com/eArmada8/ed8pkg2gltf/wiki/Transferring-a-costume-from-one-character-to-another#preparing-the-recipient-model) and [copy over the donor assets](https://github.com/eArmada8/ed8pkg2gltf/wiki/Transferring-a-costume-from-one-character-to-another#copying-assets-from-the-donor-model).  Identify the missing bones, but do not merge or delete them.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_02.png)

You will notice that I am actually missing quite a few bones, including FS01, Left and RightSA01, Left and RightSB01, BS01, and the 02 versions of those bones.  These are all skirt bones, and they are all physics bones.  (If you open up the .inf file for the model they come from {chr015.inf}, you will see many physics parameters which govern their spontaneous / calculated motion.) Towa’s model does not have skirt physics, so we will need to add them. Note that while she does not have skirt physics, this technique can also be adapted to fix incompatible physics *(e.g. changing Rixia’s skirt physics to Juna’s)*.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_08.png)

Import chr015.gltf to examine where these bones come from.  You can see all those bones are bound directly to the hips.  In the previous tutorial, we would have deleted all these groups, and transferred their weights to Hips.  This method is still valid, but it will result in a completely stiff skirt that only moves with the hips.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_03.png)

This time we want to preserve the skirt physics, so we will actually add these bones to Towa’s skeleton.  ***NOTE:*** *This can absolutely be done in Blender, by importing / exporting as FBX.  However, I will be doing this with a JSON editor, because it is actually easier to move these peripheral bones this way.  Why?  Because bone transformations are stored *relative* to their parents, which means that I do not need to adjust the matrices to account for differences in size between the donor and the recipient.  In this case, all 12 bones that we want to transfer belong to Hips, and are stored relative to the position of the hips.  Easy!*

First, let us make a list of bones that we are transferring, and their parents.  Repeating the steps of the other tutorial, I have deleted parts of Altina’s meshes that I will not use (like hair ties).  I will be keeping Towa's original legs, so Altina’s legs are also deleted.  I then use "Lock groups using VGMap" and "Delete empty (unlocked) vertex groups" similarly to the other tutorial.  I am left with 12 groups that I am transferring.

```
FS01 - child of Hips
BS01 - child of Hips
FS02 - child of FS01
BS02 - child of BS01
LeftSA01 - child of Hips
LeftSB01 - child of Hips
LeftSA02 - child of LeftSA01
LeftSB02 - child of LeftSB01
RightSA01 - child of Hips
RightSB01 - child of Hips
RightSA02 - child of RightSA01
RightSB02 - child of RightSB01
```

*Note:* If you are doing this tutorial with exactly this same model set (C_CHR015->C_CHR041), you might notice that I removed Altina's shoulder pad/shawl thing.  Why?  There are quite a few groups like sm_01 and Left_smA_01, which correspond to the shoulder pad.  However, these do not have physics parameters in the .inf file, and are animated by hand.  Therefore they are *not* good candidates for bone transfer, unless you are prepared to animate them by hand.

## Transferring bones

I am going to use [JSON Editor Online](https://jsoneditoronline.org/) to edit the metadata.  Open metadata.json for Towa on the left, and Altina on the right.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_04.png)

Here I got lucky, and 6 of the bones are consecutive.  Copy them, and paste them at the end of Towa's hierarchy.  Since Towa's last bone is 107, the new bones will become 108-113.  Repeat for the other six (again, lucky, they are all together), which will become 114-119.  If your bones are not consecutive like mine, just copy them one at a time.  *Do not paste any bones into the middle of the list! The parenting is dependent on the order, and disrupting that order will wreck the skeleton!*

Delete the inverse bind matrices ("meshname_imtx").  Unlike the transformation matrices, which are relative to their parents and are ready to bind to Towa's skeleton, the inverse bind matrices are stored as *absolute* transformations and therefore will not be accurate.  They take into account every parent bone all the way to the model root. *You do not need to understand this concept, you just need to know that these matrices are not reusable.* Delete the inverse bind matrices only (keep the transformation matrices, each is labeled "matrix"), and do not worry about providing new ones.  build_collada.py will calculate new matrices for you automatically.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_05.png)

All the parent-child relationships must be fixed.  In this case, Bones 108-113 (FS01, LeftSA01, LeftSB01, RightSA01, RightSB01, BS01) all belong to Hips, so find Hips (bone 6 on this hierarchy) and add 108-113 to the list of children.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_06.png)

Bones 114-119 (FS02, LeftSA02, LeftSB02, RightSA02, RightSB02, BS02) actually belong to bones 108-113 (FS01, LeftSA01, LeftSB01, RightSA01, RightSB01, BS01), respectively.  Update all the children numbers, setting 114 to be the child of 108, 115 to be the child of 109, and so on.  *Make sure every bone has a parent - you cannot have orphan bones or build_collada will crash!*

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_07.png)

Save your metadata.json.

## Finishing the model

You can now proceed with [connecting the donor and recipient meshes](https://github.com/eArmada8/ed8pkg2gltf/wiki/Transferring-a-costume-from-one-character-to-another#connecting-the-recipient-and-donor-meshes), and [transferring over the materials](https://github.com/eArmada8/ed8pkg2gltf/wiki/Transferring-a-costume-from-one-character-to-another#copying-materials-from-the-donor-model-textures-and-shaders).

You should now be able to run build_collada.py and, if there were no errors, RunMe.bat!

## Implementing the physics

The model should have been compiled properly and is technically useable in the game.  However, for physics to happen, you will need to inform the game engine of the physics bones.  This is done in the .inf file.

Open both chr041.inf and chr015.inf.  These are usually either in the {CS3/CS4/Reverie}/data/chr folder or the {CS3/CS4/Reverie}/data/dlc/chr folder.

Transfer over the needed physics sections (both springJoint sections and the controlUniqueJoint sections) that you need, *both for your new bones and the bones they are dependent on.*  (For example, you might think you only need FS02 if your prior model has FS01, but you will actually want to replace the old FS01 with the new FS01 and FS02, so the physics will behave the way you expect for your new mesh!)  If there are any relevant IK sections (inverse kinematics), you can copy those too.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_08.png)

In my case, since I am compiling the new model is C_CHR041_C05.pkg, I will name my new .inf file as chr041_c05.inf.  Since I plan to make this a DLC and have already changed my xml to point to the dlc folder, I saved this file as {CS3/CS4/Reverie}/data/dlc/chr/chr/chr041_c05/chr041_c05.inf.

Tah-dah!  Notice Towa's skirt gently swaying in the breeze!

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_newbones_img/01_09.png)