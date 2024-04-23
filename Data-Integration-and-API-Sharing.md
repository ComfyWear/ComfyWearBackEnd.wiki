# Data Integration and API Sharing

ComfyWear follows a cycle of training, predicting, comparing, receiving feedback, and then retraining. To enable this, data from clothing predictions, local temperature, local humidity, detected images, and user comfort feedback are integrated and sent to the FrontEnd (user). This collected data also helps continually train and improve the model. PostgreSQL is used to store this data and facilitate communication between the Frontend and Backend through API endpoints.

The API endpoints are defined in the `api_router.py` file using Django REST Framework's `DefaultRouter` or `SimpleRouter` depending on the project's configuration. The following API endpoints are available:

1. `/predict/`: Handles prediction-related operations using the `PredictViewSet`.
2. `/sensor/`: Handles sensor-related operations using the `SensorViewSet`.
3. `/comfort/`: Handles comfort-related operations using the `ComfortViewSet`.
4. `/integrate/`: Handles integration-related operations using the `IntegrateViewSet`.

Additionally, the `IntegrateViewSet` provides several specific endpoints for retrieving various data related to comfort levels and clothing labels:

- `/integrate/avg-comfort-level/`: Retrieves the average comfort level.
- `/integrate/comfort-level-distribution/`: Retrieves the comfort level distribution for all comfort levels.
- `/integrate/comfort-level-distribution/<int:comfort>/`: Retrieves the comfort level distribution for a specific comfort level.
- `/integrate/comfort-level-details/`: Retrieves the comfort level details for all comfort levels.
- `/integrate/comfort-level-details/<int:comfort>/`: Retrieves the comfort level details for a specific comfort level.
- `/integrate/label-counts/`: Retrieves the clothing label counts for all labels.
- `/integrate/label-counts/<str:label>/`: Retrieves the count for a specific clothing label.

These endpoints allow the Frontend to retrieve various aggregated data and insights related to comfort levels and clothing labels. The data is processed and returned by the corresponding methods in the `IntegrateViewSet` class defined in the `views.py` file.

The `IntegrateViewSet` class utilizes helper methods to calculate and retrieve the required data:

- `_get_average_comfort_level`: Calculates the average comfort level based on the provided comfort data.
- `_get_comfort_level_distribution`: Retrieves the comfort level distribution based on the provided comfort data.
- `_group_data_by_integration`: Groups the comfort data by integration, including comfort levels, upper labels, lower labels, temperatures, and humidities.
- `_get_comfort_level_details`: Calculates the comfort level details based on the grouped data by integration.
- `_get_label_counts`: Retrieves the clothing label counts based on the predicted upper and lower labels.

These helper methods process the data stored in the PostgreSQL database and return the results in the appropriate format for the API endpoints.

By integrating the data from various sources and providing these API endpoints, ComfyWear enables seamless communication between the Backend and Frontend, allowing the Frontend to retrieve the necessary data for displaying insights, graphs, and relationships related to comfort levels and clothing choices.