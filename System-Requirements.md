### GPU 

GPU card is highly recommended on the client side. For example GeForce GTX 1050 Ti  was able to run all the models.  

Internal or built-in graphics chip (e.g. HD, UHD) can run mostly light models such as: "Full Brain GWM (light)", "Compute Brain Mask (FAST)", or "Extract the Brain (FAST)", but they can't run relatively large models such as "Full Brain GWM (large)", "FS aparc+aseg Atlas 104 (failsafe)" or "Cortical Atlas 50".

### Memory

System memory of 16 GB or or higher is recommended on the client side.

### Browser 

Brainchop needs a browser that supports JS ES6 version and webgl2 . For JS ES6 requirement, simply any browser version released on or after 2018 should satisfy this requirement. For a list of all compatible browsers please refer to this [link](https://caniuse.com/es6). 

For browsers compatible with webgl2, please refer to this [link](https://caniuse.com/webgl2). 

### Verified H/W and S/W 

Brainchop models have been tested on different platforms, a list of verified GPUs and software can be found [here](https://docs.google.com/spreadsheets/d/1PU4p6oN4aBfTbXZ8pO6n8fc890Y5Ck0agsIZbm_FO3I/edit#gid=0).

Users can check their browser resources window by click on ![Screenshot 2023-03-08 at 05-52-15 Brainchop](https://user-images.githubusercontent.com/36082112/223694864-5683ebf8-a390-42cd-ac55-ac857fddd9c1.png) icon in the UI taskbar. 

<div align="center">

![Screenshot from 2023-03-10 16-32-06](https://user-images.githubusercontent.com/36082112/224432813-1e7d4d7f-6daf-45ad-9ab0-3b903fb70eee.png)

</div>

**Recommended Texture Size for segmentation models**: 

**Subvolume GWM (failsafe)** : Gray and white matter segmentation model. This model partitions T1 image into cubes of smaller 64x64x64 size and processes one at a time. This helps to overcome browser limitations but leads to longer computation and lower accuracy.

**Full Brain GWM (light)**: At least texture size of  **9159**. 

**Full Brain GWM (large)**: At least texture size of  **13585**.

**Extract the Brain (FAST)** : At least texture size of  **9159**.
                  
**Extract the Brain (High Acc)** : At least texture size of  **13585**.
                                                                   

**Compute Brain Mask (FAST)** : At least texture size of  **9159**. 
                                 

**Compute Brain Mask (High Acc)**: At least texture size of  **13585**.
                     
                                 
**Cortical Atlas 50**: Texture size of **16384** is recommended.
                               
**FS aparc+aseg Atlas 104**: At least texture size of 18121. Recommended **32768**.
                                
**FS aparc+aseg Atlas 104 (failsafe)**:At least texture size of **16384**.