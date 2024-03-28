# Frequently Asked Questions
* [What is Brainchop?](#Q1)
* [How Brainchop maintain end user data privacy?](#Q2)
* [Why some outputs may not show up?](#Q3)

### <a name='Q1'></a> What is Brainchop?

[Brainchop](https://github.com/neuroneural/brainchop) is a web-based tool that allows scientists and clinicians to perform volumetric analysis of structural Magnetic Resonance Imaging (MRI) using pre-trained deep learning models, without the need for technical expertise or setup of AI solutions. 

### <a name='Q2'></a> How Brainchop maintain end user MRI data privacy?

To preserving end-user MRI data privacy, unlike traditional web applications, brainchop operates within the browser environment by performing client-side processing to process the end-users data locally on their machines without the need for server-side processing and the associated privacy and portability issues.


### <a name='Q3'></a> Why some outputs may not show up?

![Screenshot 2024-03-28 at 01-48-58 Brainchop](https://github.com/neuroneural/brainchop/assets/36082112/17521afc-916d-4078-b24a-53d8ea2e2544)

There are multiple reasons can cause the inference model produce no output or non expected output, these reasons includes and not limited to the following:

**1- The browser:**  Sometimes changing the browser can solve this issue.   

**2- The sample:** If the sample is clinical scan it may not show output with small models such as GWM light models.  Try to use more robust models.

**3- The model:** If the issue resulted from a model fast version (e.g. Aparc+Aseg 104 (High Mem, Fast) ), try to use the low memory and slow version of the model (e.g. Aparc+Aseg 104 (Low Mem, Slow) ).  

Finally if you need help with any issue please feel free to report the [issue](https://github.com/neuroneural/brainchop/issues/new) or open a [discussion](https://github.com/neuroneural/brainchop/discussions/new/choose). 


