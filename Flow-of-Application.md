# Flow of Application
The flow of the ComfyWear application is as follows:

1. Training: The project starts by training the fashion detection model (Yolov9) using the DeepFashion2 dataset to recognize different clothing styles.
2. User Input: When a user sends an image, sensors simultaneously collect local temperature and humidity data.
3. Clothes Detection: The fashion detection model analyzes the user's image to identify the type and color of clothes worn.
4. Comfort Level Prediction: The identified clothing style, along with the local temperature and humidity, is used to classify the user's comfort. The project plans to use a Decision Tree model for this classification, which can predict the comfort level (1-5).
5. Feedback to User: The system sends the following information back to the user through an API endpoint:
6. User Feedback Collection: Users can provide feedback on their actual comfort, which is collected in the database. This feedback is used to train and enhance the model for more accurate future predictions.