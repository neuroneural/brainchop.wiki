Brainchop is designed with the current version to support T1 weighted MRI volume segmentation in the browser. The input must be a T1 brain volume in the Nifti format.

This example shows the best practice to use Brainchop with sample data from MRI public  human brain datasets such as [Mindboggle101](https://www.synapse.org/#!Synapse:syn18486911),  where we can download the brain MRI sample: 

<br>

                            NKI-RS-22_volumes/NKI-RS-22-1/t1weighted.nii.gz

The T1 sample has a shape of  [192,256,256]   with 32 bits voxel values. 


<br>
<br>

### 1 - Preprocessing Data

T1 image needs to be in volumetric shape 256^3, scaled and resampled to 1 mm voxels as a preprocessing step for proper results. This preprocessing can be made automatically in Brainchop UI by calling  **mri_convert.js** .


<br>



https://user-images.githubusercontent.com/36082112/223041239-4ebda1cb-3a00-427d-850d-d706d893940b.mp4


<br>
<br>
<br>

### 2 - Data Enhancements 

After reshaping/scaling/resampling the input MRI, Brainchop can run basic volumetric enhancement operations to improve the inference results and input data visualization, such as threshold voxel values, remove noisy voxels around the brain by using the 3D Connected components algorithm, and increase the global brain contrast by using volumetric histogram equalization.  


<br>

https://user-images.githubusercontent.com/36082112/223043801-a7cdf5d5-9f40-410d-a165-952ccaa624d4.mp4


<br>
<br>
<br>

### 3 - Inference 

Multiple pre-trained models are available with Brainchop for full-volume and sub-volumes inference, including brain masking, gray matter white matter (GMWM) segmentation models, in addition to brain atlas models for 50 cortical regions and 104 cortical and sub-cortical structures.  

<br>

https://user-images.githubusercontent.com/36082112/223046085-292bf8cc-0610-41bc-8114-702fa3667228.mp4


<br>
<br>
<br>


### 4 - Output visualization

Brainchop supports 3D real-time rendering of the input and output volume by using Three.js  with Region of Interest (ROI) selection capability. 

Typically 3D noisy regions may result from the inference process due to possible bias,  variance, and irreducible error (e.g., noise with data). To remove these noisy volumes, we designed a  3D connected components algorithm to filter out those noisy regions. After verifying the output, it can be saved locally in Nifti file format.

<br>


https://user-images.githubusercontent.com/36082112/223046813-a4db5c38-01d1-4488-af89-1261fbb97f05.mp4





