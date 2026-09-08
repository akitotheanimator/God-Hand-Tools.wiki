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
>* 2: Position Z (Single pose)
>* 3: Rotation x (Single pose)
>* 4: Rotation y (Single pose)
>* 5: Rotation z (Single pose)
>* 6: Scale x (Single pose)
>* 7: Scale y (Single pose)
>* 8: Scale z (Single pose)

>* 16: Position x (Quantized Precision)
>* 17: Position y (Quantized Precision)
>* 18: Position z (Quantized Precision)
>* 19: Rotation x (Quantized Precision)
>* 20: Rotation y (Quantized Precision)
>* 21: Rotation z (Quantized Precision)
>* 22: Scale x (Quantized Precision)
>* 23: Scale y (Quantized Precision)
>* 24: Scale z (Quantized Precision)

>* 50: Position x (Semi Precision)
>* 51: Position y (Semi Precision)
>* 52: Position z (Semi Precision)
>* 53: Rotation x (Semi Precision)
>* 54: Rotation y (Semi Precision)
>* 55: Rotation z (Semi Precision)
>* 56: Scale x (Semi Precision)
>* 57: Scale y (Semi Precision)
>* 58: Scale z (Semi Precision)

>* 80: Position x (Full Precision)
>* 81: Position y (Full Precision)
>* 82: Position z (Full Precision)
>* 83: Rotation x (Full Precision)
>* 84: Rotation y (Full Precision)
>* 85: Rotation z (Full Precision)
>* 86: Scale x (Full Precision)
>* 87: Scale y (Full Precision)
>* 88: Scale z (Full Precision)

if the RS flag is 1, the bone that contains the RS flag will wait till it reach 2 more bone iterations. after it, the bone will be calculated using the root space.

# Reading the data: Type diferences
depending on the curve type, it changes the way the file tells the bone coordinate data.

### Single Pose
for all single pose curves, the coordinate information is given right away in the **KA Field**.

>|   BI        |   CT          |  KC          |  RS  |  KA  |
>| -------------| -------------| -------------| -------------| -------------|
>|  -1          |     1 (It's a pose type.)          |       3 (Either the pose duration or the pose start)     |  0   |  0.140 (Position Y coordinate.)   |

### Quantized Precision
In this type, the keyframes uses a Quantization method to reduce massively the file size. It can result in animation innacuracies, but it's highly efficient for the ps2 memory.

>|   BI        |   CT          |  KC          |  RS  |  KA  |
>| -------------| -------------| -------------| -------------| -------------|
>|  -1          |     16 (It's a quantized type.)          |       3     |  0   |  512(data adress)   |


All the keyframe data lies on the KA adress.
Now, for the calculation of the curves, the file introduces another header. The keyframe header. I promise it's the last header you need to hear of.

It consists of 6 values:
>|   0x00 (HPFloat) |   0x02 (HPFloat) |  0x04 (HPFloat)  |  0x06 (HPFloat)  |  0x08 (HPFloat)  |  0x0A (HPFloat)  |
>| -------------| -------------| -------------| -------------| -------------| -------------|
>|  P(HPFloat)        |   PD(HPFloat) |  M0(HPFloat)   |  DM0(HPFloat)   |  M1(HPFloat)   |  DM1(HPFloat)   |


![hea](https://github.com/user-attachments/assets/1ee1636e-ba10-4b9c-98c6-108c792283f5)


_Where:_
* **P (Lowest Y Value)** is the lowest Y value that the curve had reached.
* **PD (Y Value Delta)** is the highest Y value that the curve had reached.
* **M0 (Lowest Outgoing Derivate Value)** is the lowest Outgoing Derivate value that the curve had reached.
* **DM0 (Lowest Outgoing Derivate Delta)** is the highest Outgoing Derivate value that the curve had reached.
* **M1 (Lowest Incoming Derivate Value)** is the lowest Incoming Derivate value that the curve had reached.
* **DM1 (Lowest Incoming Derivate Delta)** is the highest Incoming Derivate value that the curve had reached.

The delta values plays crucial role. The deltas are the product of (highest value - lowest value) / 255.

HPFloat is a special type of half float, it's essentially a IEEE float.
However, God Hand HPFloats has a 1 bit sign, 6 bit exponent, 9 bit significand and a bias of 47, the bias makes all the difference on the output.
the bias compensates the smaller numbers, concentrating most of the precision on the smaller values, which fits for the purpose that the type is used for (Animations that the character doesn't dislocate too far away from the global pivot). But because of that, computed bigger values lose a lot of precision ingame.


The keyframes are computed as hermite interpolations.
on Mot files, the curves are splitten in some smaller key datas. (P,Pd,M0,dM0,M1,dM1).
they serve as a guide to resemble the keyframe curve.


Now, finally the keyframes. After the 12 bytes header, the file gives the keyframe data of the curve.

>|   0x00 (Byte) |   0x01 (Byte) |  0x02 (Byte)  |  0x03 (Byte)  |
>| -------------| -------------| -------------| -------------|
>|  T(Byte)        |   QV(Byte) |  QM0(Byte)   |  QM1(Byte)   |


![hea](https://github.com/user-attachments/assets/192d6d34-2a24-42bb-8640-0ddc85e5b3b6)


_Where:_
* **T (Time)** is the relative time of the current keyframe since the last keyframe time.
* **QV (Quantized Value)** is the Quantized value of P.
* **QM0 (Quantized Outgoing derivate)** is the Quantized value of M0.
* **QM1 (Quantized Incoming derivate)** is the Quantized value of M1.

to asemble the full curve, the concept of it is pretty simple.
first, you convert the relative time of the keyframes to absolute, by iterating each keyframe value, and adding the value to each keyframe time.

For each keyframe, it has a "QV" value.
Since it's a byte, it can range from 0 to 255.
The idea is that when QV is 0, the value is equals the lowest computed value of the curve, and when it is 255, it is the highest one.

i.e: if P = -130, and PD is 130, then:


* when QV = 0, the returning value is -130.
* when QV is 255, the returning value is 130.
* when QV is 80, the returning value is approx. −48.43.



With that clarified, That's how the full value is computed:
> **P0 = P + PD * QV**

you can compute the other variables (M0, M1) using the same formula.


after that, the game computes the hermites curves in game using a interpolation method. We will be using the cubic interpolation formula.


values between key frame i to i+1, at frame (frame):


>* float p0 = keyframeHeader.P + keyframeHeader.PD * keyFrame[i].QV
>* float m0 = keyframeHeader.M1 + keyframeHeader.DM1 * keyFrame[i].QM1

notice how we will be defining the value of p1 and m1 from the next keyframe. That's because M0 is a arrow that will be telling how the curve will be
bending from the start(P0), since this interpolation will interpolate the value from P0 to P1, M1 will be telling how the curve will bend from the
finish(P1).

![hermite-curve-l](https://github.com/user-attachments/assets/5da06cec-9ed6-4f90-9d49-d4e0bb4d97a6)



>* float p1 = keyframeHeader.P + keyframeHeader.PD * keyFrame[i+1].QV
>* float m1 = keyframeHeader.M0 + keyframeHeader.DM0 * keyFrame[i+1].QM0
>* float t = (float)(frame - keyFrame[i].T)/(keyFrame[i+1].T - keyFrame[i].T)
>* float val = (2*t^3 - 3*t^2 + 1)*p0 + (t^3 - 2*t^2 + t)*m0 + (-2*t^3 + 3*t^2)*p1 + (t^3 - t^2)*m1;


and that's how the curves are handled on the quantized type.
### Semi Precision
This type works just like the quantized one. it's the most precise quantized curve. Because of that, the readen values changes.

Since the quantization precision is almost perfect, the values readen are doubled up.
for the curve header, it takes up 24 bytes.

>|   0x00 (Float) |   0x04 (Float) |  0x08 (Float)  |  0x0C (Float)  |  0x10 (Float)  |  0x14 (Float)  |
>| -------------| -------------| -------------| -------------| -------------| -------------|
>|  P(Float)        |   PD(Float) |  M0(Float)   |  DM0(Float)   |  M1(Float)   |  DM1(Float)   |

and for the keyframes, it takes 8 bytes.
in this type, T is absolute to the keyframe time.

>|   0x00 (UInt16) |   0x02 (UInt16) |  0x04 (UInt16)  |  0x6 (UInt16)  |
>| -------------| -------------| -------------| -------------|
>|  T(UInt16)        |   QV(UInt16) |  QM0(UInt16)   |  QM1(UInt16)   |

The calculation is the same as the quantized type. The logic too.
### Full Precision
In this type, the keyframes tells the whole values of the curves, with full precision. This type of curves usually take a lot more storage, but it's precision on any value is perfect.

similar as the Quantized Type, you determine the curves from the adress.
>|   BI        |   CT          |  KC          |  RS  |  KA  |
>| -------------| -------------| -------------| -------------| -------------|
>|  -1          |     80 (It's a full precision type.)          |       3     |  0   |  512   |

However, on this type, the keyframe header is not used. it just tells the value of **(Absolute)T, P, M0, M1** right away.

>|   0x00 (UInt16) |   0x04 (Float) |  0x08 (Float)  |  0xC (Float)  |
>| -------------| -------------| -------------| -------------|
>|  T(UInt16)        |   V(Float) |  M0(Float)   |  M1(Float)   |

That means no further steps are required.
These values already can be used to a cubic interpolation.

as far as i know, this is the most straightforward type of curbe. There are more types that i didn't researched further, like the ones from 64.
