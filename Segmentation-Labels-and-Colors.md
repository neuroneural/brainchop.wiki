Optionally additional two JSON files can be added to brainchop:  labels.json  file to annotate the output labels,  and the colorLUT.json  file to apply customized colors to the segmentation regions. 

The schema of  the  labels.json file can be  such as:

                            {"0": "background", "1": "Grey Matter", "2": "White Matter"}

The object keys  “0”, “1” and “2”  must be numbers represent expected labels resulting from the inference model, and the values are the associated annotations for each key   


For  colorLUT.json  file, it is another optional file with the following schema:

                            {"0": "rgb(0,0,0)", "1": "rgb(0,255,0)", "2": "rgb(0,0,255)"}

Where the json keys must be numbers represent the segmentation labels, and the value represents the color associated with that label in rgb format. Loading above files can be done using model browsing option from model list
