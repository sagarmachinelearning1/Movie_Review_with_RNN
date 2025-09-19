This is a simple Streamlit web app for checking the sentiment of IMDB movie reviews. It uses a pre-trained Simple RNN model to predict whether a review is positive or negative. The model was trained using the IMDB dataset available in Keras.

In this project, the model uses ReLU activation in the hidden layers and a sigmoid activation in the output layer. The sigmoid function gives a value between 0 and 1, which shows how likely the review is positive. If the value is above 0.5, the app shows the sentiment as positive; otherwise, it shows negative.

To try it out, just type a movie review into the text box, click the "Classify" button, and the app will display the result along with a confidence score.

To run the app, make sure you have Python installed along with libraries like TensorFlow, NumPy, and Streamlit. After that, open a terminal and run:streamlit run app.py

Note: This is just a learning project made for practice or demonstration. It's not meant to be used in real-world applications or production environments.