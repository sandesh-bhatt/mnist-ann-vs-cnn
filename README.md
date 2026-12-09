1. ANN Accuracy: The ANN model achieved a test accuracy of 98.07%, correctly classifying 9,807 out of 10,000 test images.

2. CNN Accuracy: The CNN model achieved a higher test accuracy of 99.30%, correctly classifying 9,930 out of 10,000 test images.

3. Incorrect Predictions: ANN misclassified 193 images, whereas CNN misclassified only 70 images.

4. Training Time: ANN completed training in 150.35 seconds, while CNN took 761.06 seconds. Therefore, ANN was approximately 5 times faster.

5. Early Stopping in ANN: ANN training stopped at Epoch 21 due to the EarlyStopping callback. The best model weights were restored from Epoch 16.

6. Early Stopping in CNN: CNN training stopped at Epoch 12 because validation loss stopped improving. The best model weights were restored from its best validation-loss epoch.

7. Test Loss: CNN achieved a lower test loss of 0.0244, compared to ANN's 0.0750, indicating better predictive performance.

8. Feature Extraction: CNN performed better because convolutional layers extract spatial features such as edges, curves, and patterns from handwritten digits.

9. Computational Efficiency: ANN required less training time and computational resources compared to CNN.

10. Final Result: CNN performed better in terms of accuracy and classification, whereas ANN was faster to train. Therefore, CNN is more suitable for handwritten digit recognition, while ANN is useful when training speed and computational efficiency are priorities.
