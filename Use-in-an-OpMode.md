# Use in an OpMode

In this example, we'll use `ConceptTensorFlowObjectDetection`, but it will work in any OpMode as long as you tell the TFLite Engine to use the correct model.

On [Line 55](https://github.com/FIRST-Tech-Challenge/SkyStone/blob/master/FtcRobotController/src/main/java/org/firstinspires/ftc/robotcontroller/external/samples/ConceptTensorFlowObjectDetection.java#L55), edit
```java
private static final String TFOD_MODEL_ASSET = "Skystone.tflite";
```

to

```java
private static final String TFOD_MODEL_ASSET = "detect.tflite"; // or whatever your model filename is
```

This tells the TFLite Engine to use the `detect.tflite` as the inference model.

After configuring the filename, you can now use TFoD with the new model.