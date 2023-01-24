By setting the width of the handle to 0 it is possible to create only pads that can be combined with a border to reinforce the adhesion of the part.

![Width set to zero](https://github.com/5axes/SpoonAntiWarping/blob/main/images/Width_0.png)

Setting the width to zero should not create any problems in cura which will not see the attachment when he slice the model.

![Width set to zero render](https://github.com/5axes/SpoonAntiWarping/blob/main/images/Width_0_render.png)

You can also set a value slightly larger than the minimum line width. In this case the creation of the Brim will be slightly different with a line separation.

![Width set to 0.1 mm](https://github.com/5axes/SpoonAntiWarping/blob/main/images/Width_0-1.png)

In this case all the lines will be created in a contiguous manner around the model, ensuring a better adhesion of the border.