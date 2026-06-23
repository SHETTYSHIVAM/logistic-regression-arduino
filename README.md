**Overview**
- **Purpose**: Demonstrates running small ML models on an Arduino (logistic regression + decision tree) using a 8x8 MNIST-like input.

**Files**
- **Sketch**: [mnist/mnist/mnist.ino](mnist/mnist/mnist.ino) — main Arduino sketch with quantized int8 and float-weight predictors.
- **Float weights**: [mnist/weights/coef_float.txt](mnist/weights/coef_float.txt)
- **Float biases**: [mnist/weights/bias_float.txt](mnist/weights/bias_float.txt)
- **Quantized weights/biases**: embedded in [mnist/mnist/mnist.ino](mnist/mnist/mnist.ino)
- **Notebooks**: `decision_tree.ipynb`, `train-lr.ipynb` (training / exploration helpers)

**Usage**
- Open the sketch in the Arduino IDE or build with `arduino-cli`.
- The sketch prints the predicted digit to Serial at 115200 baud.

**How To Switch Models**
- Quantized logistic regression (default):
  - In `setup()` the code calls `mnist_logistic_regression_predict()`.
  - To use float weights, replace with: `int pred = mnist_logistic_regression_predict_float();`
- Decision tree:
  - The decision tree function expects normalized features. Replace `setup()` code with:

```cpp
float normalised[INPUT_SIZE];
normalise(normalised);
int pred = decision_tree_predict(normalised);
```

**Notes**
- Float weights use more flash/RAM; quantized int8 version reduces memory usage.