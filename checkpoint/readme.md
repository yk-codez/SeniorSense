
YK CheckPoint Readme
_____________________________________________________________________

Team Members:

Yoav Krieger
Sawyer Bailey
Device: Raspberry Pi: ID#: 986257
_____________________________________________________________________

Optimization Strategies Used:

Changed the window size to 75 to improve real time accuracy
Reduced the number and size of layers within the model.
Increased the drop size from (0.2) -> (0.3)
changed from relu to leakyrelu to help learn better gradients
_____________________________________________________________________

Before Optimization:

Accuracy: 69%
Model Size: 239 KB (.tflite)
Inference Time: 0.045397043228149414
_____________________________________________________________________

After Optimization:

Accuracy: 95%
Model Size: 46 KB (.tflite)
Inference Time: 0.04421496391296387
_____________________________________________________________________

Scripts Used:

Model Notebook: fall_detect_nn_75np_Yoav_Krieger.ipynb
Pi Inference Script: predict_nn_model_window_75np_Opt_SLIDE.py
TFLite Model: YK_75_window3.tflite
_____________________________________________________________________

Notes:

Both before and after optimization inference times were the same
