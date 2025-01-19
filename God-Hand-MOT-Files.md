God hand has MOT files. Which each one store informations of curves, used for skeleton animations. Sometimes god hand uses some curve properties as other Object properties, I.E: Bone 28 of gene's armature controls the camera position, Bone 29 controls the camera "Look At" position, and Rotation Y of bone 28 controls the camera FOV.

# *This wiki is NOT programmer friendly.*
*This wiki assumes you're a experienced programmer and that you know what you're doing.*


# Header
First of, let's start from the MOT file header.

>|   0x00 (UInt32) |   0x04 (UInt16) |  0x06 (Byte)  |  0x07 (Byte)  |
>| -------------| -------------| -------------| -------------|
>|  MN(UInt32)        |   FC(UInt16) |  PC(Byte)   |  LF(Byte)   |

![hea](https://github.com/user-attachments/assets/a9962fbb-8831-4769-89cd-376b19e39567)


_Where:_
* **MN (Magic Number)** is the file's Magic Number (MOT File identifier).
* **FC (Frame Count)** is the number that determines how much frames the animation contains.
* **PC (Property Count)** is the number that determines how many keyed properties the animation contains.
* **LF (Loop Flag)** is the flag that determines if the animation loops or not.

# Curve Headers
After that, the file informs the curve headers on the Property Block.
Each curve is a "Property" in the nature of the file. So you can determine the adress that the Property Block ends.

Each property has 12 Bytes. each byte informs as follows:

>|   0x00 (SByte) |   0x01 (Byte) |  0x02 (UInt16)  |  0x04 (UInt32)  |  0x08 (UInt32)  |
>| -------------| -------------| -------------| -------------| -------------|
>|  BI(SByte)        |   CT(Byte) |  KC(UInt16)   |  RS(UInt32)   |  KA(UInt32)   |


![hea](https://github.com/user-attachments/assets/34cd9ada-6956-453b-9b2a-99cba0c845e1)




_Where:_
* **BI (Bone Index)** is the bone that the curve animates. The Bone index contemplate the order that the bones on the model file were added, -1 meaning the curve animates the root bone.
* **CT (Curve Type)** is the number that determines the type of transform that the curve represents.
* **KC (Keyframe Count)** is the number that determines how much keyframes the curve has.
* **RS (Root Space)** is a flag that determines if the bone will be animated using the root space instead of the parent bone space.
* **KA (Keyframes Adress)** tells the adress (relative to the file start adress) that the keyframe data will be given.

**Some curve types i have discovered:**

>* 0: Position x (Single pose)
>* 1: Position y (Single pose)
>* 2: Position y (Single pose)
>* 3: Rotation y (Single pose)
>* 4: Rotation y (Single pose)
>* 5: Rotation y (Single pose)

>* 16: Position x (Quantized Precision)
>* 17: Position y (Quantized Precision)
>* 18: Position y (Quantized Precision)
>* 19: Rotation y (Quantized Precision)
>* 20: Rotation y (Quantized Precision)
>* 21: Rotation y (Quantized Precision)

>* 80: Position x (Full Precision)
>* 81: Position y (Full Precision)
>* 82: Position y (Full Precision)
>* 83: Rotation y (Full Precision)
>* 84: Rotation y (Full Precision)
>* 85: Rotation y (Full Precision)

# Reading the data: Type diferences
depending on the curve type, it changes the way the file tells the data.

### Single Pose
for all single pose curves, the coordinate information is given right away in the **KA Field**.

>|   BI        |   CT          |  KC          |  RS  |  KA  |
>| -------------| -------------| -------------| -------------| -------------|
>|  -1          |     1 (It's a pose type.)          |       3 (Either the pose duration or the pose start)     |  0   |  0.140 (Position Y coordinate.)   |