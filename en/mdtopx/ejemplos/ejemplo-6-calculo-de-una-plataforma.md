# Example 6: Calculation of a platform with its slopes
<!-- id: ejemplo-6-calculo-de-una-plataforma -->
<!-- origen: d9dd0905de88f90cd9cb2206f9a1af401886ec2d -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the terrain in the *datos* folder. This example has no results to compare with: you obtain them by following the process.

* Category: Civil engineering.
* Level: Intermediate.
* Duration: 10 minutes.

## Objective

Project a platform (earthwork pad) onto the digital terrain model, with slopes and berms, and calculate the earthwork volumes.

## Initial files

In the *datos* folder:

* *Terreno original.MDT*: the digital model of the original terrain.
* *limite explanacion.bin*: the boundary of the platform, in Digi BIN format.

## Process

1. Open the terrain with the **Open initial data** button.
2. Calculate the platform: **DTM tools** tab, **Civil products** group, **Platforms** button. Enter *limite explanacion.bin*, in the *datos* folder, as the platform file, and indicate that it is the boundary of the platform. See [Platforms](../herramientas-mdt/plataformas.md).
3. In the same dialog box, set a 1-2 slope in cut and in fill, with a berm half a metre wide every 4 metres in both, and turn on the volume calculation.

   ![Platforms dialog box](../../images/image-180.png)

## Expected results

* *Plataforma de Terreno original*: the digital model with the platform and its slopes.

  ![Platform on the original terrain](../../images/image-181.png)

* *Cubicación de Plataforma de Terreno original*: the comparison with the original terrain (cut and fill).

  ![Volumes of the platform](../../images/image-182.png)
