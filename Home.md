Two problems

What is core concept of business?

### Business Problem1: 
Categorisation of emails based on their content to tasks. 

**Technology Requirement**:
1. GCP/Watson/Spacy NLP Classifier api access credentials
2. Webserver with IIS/Apache (cloud based or local)
3. Python 3.5 and latest with Google cloud/Watson, Flask, Pandas, Numpy, Scikit-learn and re(regex library).

**Methodology:**
Planning to implement cloud based methodology using Google/Watson Cloud based NLP classifier models.

![concept diagram](https://github.com/srihari4mbatech/Problem_solution/blob/master/EMAIL%20classification%20Model.jpg)

**Life Cycle of Project:**
1. Data Extraction from train dataset of emails
2. Data Cleaning of train data set of emails
3. Loading the data cloud api
4. Do descriptive analysis (frequency distribution of high frequency words, frequency of labels,maximum length of emails, Entity analysis)
5. Train and test model using Spacy ML NLP classifiers/ Watson ML NLP classifier
6. Build Flask micro web service to access the built model
7. Access Rest API to get category of email by providing content of email to the model.


**Limitations:**
1. GCP needs at least 20 words for classifying the document; custom labels is not supported. Still we can build classifier ([example](https://github.com/GoogleCloudPlatform/MiniCat))
2. Watson needs at least 5 words to classify the document and train data should not be more than 20,000 rows.And maximum length of text value of a row should not be more than 1024 characters.

### Business Problem2: 
Build a chatbot for making outbound calls to costumer. And get the details about loan requirement and more information, and take a decision whether loan is suggestible or not.

![Chat Bot Flow Diagram](https://github.com/srihari4mbatech/Problem_solution/blob/master/Chartbot.jpg)


[Helpful Link](https://www.altexsoft.com/blog/datascience/comparing-machine-learning-as-a-service-amazon-microsoft-azure-google-cloud-ai/)