# Models

ComfyWear utilizes the following models:

1. People Detection Model: Employs Yolov9 for detecting people in images. It is trained on a dataset specifically curated for human detection.
2. Fashion Detection Model: Utilizes Yolov9 for identifying clothing items in images. It is trained on the DeepFashion2 Dataset, which includes a wide variety of clothing categories and styles.
3. Segment Anything Model (SAM): Applies the Segment Anything Model (SAM) for precise segmentation of clothing items within the detected bounding boxes. SAM is a state-of-the-art model capable of accurately segmenting objects in images.
4. Comfort Classification Model: Employs a classification machine learning approach, such as a Decision Tree, to estimate the user's comfort level based on the primary data, including clothing choices, local temperature, and humidity.

# Analytic Techniques

ComfyWear applies the following analytic techniques:

## Fashion Detection Model (Yolov9):
1. Fine-Tuning: The pre-trained Yolov9 model is fine-tuned on the DeepFashion2 dataset to adapt it specifically for fashion detection. Fine-tuning involves training the model on a smaller dataset relevant to the task at hand, allowing it to learn domain-specific features and improve performance.
2. Data Augmentation: To enhance the model's ability to generalize and handle variations in fashion images, data augmentation techniques are applied. These techniques include random rotations, flips, crops, and color adjustments, which artificially increase the diversity of the training data.
3. Batch Normalization: Batch normalization is used to normalize the activations of the model's layers during training. It helps in stabilizing the training process, reducing the sensitivity to initial weights, and allowing for higher learning rates, leading to faster convergence and improved model performance.
4. Multi-Scale Image Handling: Yolov9 is designed to handle images at multiple scales, enabling it to detect fashion items of different sizes. This is achieved by using a feature pyramid network (FPN) that combines features from different layers of the model, allowing it to capture both high-level and low-level information.
5. Loss Function Tuning: The loss function used during training is carefully tuned to optimize the model's performance for fashion detection. The loss function typically consists of components for object localization (bounding box regression) and object classification. The weights of these components are adjusted to strike a balance between accurate localization and classification.
6. Attention Mechanisms: Attention mechanisms are incorporated into the Yolov9 architecture to help the model focus on relevant regions of the image for fashion detection. Attention allows the model to assign higher importance to specific areas, enhancing its ability to capture fine-grained details and improve detection accuracy.

## Decision Tree Model:
1. Feature Engineering: Domain knowledge is utilized to create meaningful features for the Decision Tree model. This involves selecting and transforming relevant variables, such as clothing insulation values, temperature ranges, and humidity levels, to capture the relationships between these factors and user comfort.
2. Cross-Validation: Cross-validation techniques, such as k-fold cross-validation, are employed to assess the model's performance and prevent overfitting. The data is divided into multiple subsets, and the model is trained and evaluated on different combinations of these subsets to obtain a more robust estimate of its performance.
3. Regularization: Regularization techniques, such as setting a maximum depth for the Decision Tree or using pruning methods, are applied to control the model's complexity and prevent overfitting. Regularization helps in finding a balance between model simplicity and its ability to generalize well to unseen data.

These analytic techniques are carefully selected and implemented to optimize the performance and accuracy of the Fashion Detection Model and the Comfort Classification Model in the ComfyWear project.