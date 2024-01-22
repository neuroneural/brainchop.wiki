### **Miscellaneous:**


**Call script lib from console:**  

var script = document.createElement('script');

script.type = 'text/javascript';

script.src = 'https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js';

document.head.appendChild(script);


**Check whether the device supports 32 bit textures:**

tf.ENV.getBool('WEBGL_RENDER_FLOAT32_CAPABLE'), if this is false then the device only supports 16 bit floating point textures.

tf.ENV.getBool('WEBGL_RENDER_FLOAT32_ENABLED') to check if TensorFlow.js is currently using 32 bit textures.