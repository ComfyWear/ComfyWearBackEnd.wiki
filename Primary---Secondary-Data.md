# Primary Data

ComfyWear relies on the following primary data sources:

- Image from User: Images or videos submitted by users are utilized to identify clothing types and predict people's body temperature.
- Local Temperature Data: Local temperature readings (sourced from Kidbright) concurrent with the user's image/video submission are incorporated to establish a baseline for temperature prediction. This data significantly influences the outcome.
- Local Humidity Data: Local humidity readings (sourced from the KY-015 sensor) concurrent with the user's image/video submission are incorporated to establish a baseline for temperature prediction. This data significantly influences the outcome.
- User Feedback on Actual Comfort Level: After initial predictions, users have the option to report their actual comfort. This feedback is crucial for refining and enhancing the accuracy of the model for future predictions.

# Secondary Data
ComfyWear utilizes the following secondary data source:

- [DeepFashion2 Dataset]("https://github.com/switchablenorms/DeepFashion2"): A comprehensive fashion dataset containing 491K diverse images of 13 popular clothing categories from both commercial shopping stores and consumers. This dataset is used to train the Yolov9 model for the clothes detection tasks.