God hand has MOT files. Which each one store informations of curves, used for skeleton animations. Sometimes god hand uses some curve properties as other Object properties, I.E: Bone 28 of gene's armature controls the camera position, Bone 29 controls the camera "Look At" position, and Rotation Y of bone 28 controls the camera FOV.

# *This wiki is NOT programmer friendly.*
*This wiki assumes you're a experienced programmer and that you know what you're doing.*

>|     0 (Byte) |     1 (Byte) |  2 (Byte)    |  4 (Int32)   |  8  (Int32)  |  12  (Int32) |
>| -------------| -------------| -------------| -------------| -------------| -------------|
>|  NULL        |   FGMQ(Byte) |  GEQ(Byte)   |  MSO(UInt32) | SSSO(UInt32) | SSEO(UInt32) |
>| FSPO(UInt32) |     NULL     |     NULL     |     NS       |     NS       | FEPO(UInt32) |