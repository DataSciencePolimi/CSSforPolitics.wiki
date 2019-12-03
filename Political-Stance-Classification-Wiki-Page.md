This project has been implemented on PyCharm editor.

The python file which initiates the execution of the project is StanceMain.py, so you need to run that file.

In ml_utils.py, it exists more than one model to run many experiments and decide which one performs best. In this case, we use the SVM model with a linear kernel. For the features, again there are many alternatives under ml_utils, and we used TfIdf feature transformation with uni-bi-tri grams features.

After defining the model and features that will be running, now the build_model function under the class StanceClassifier will be called.

