# 1 - Explication des concepts

First, in this section we have to know the main goal of the differents concept used to build the POC step by step.

#### Definition of Concepts : 

##### A - Moteur d'Octroi : 

> GenAI POC idea :

     1. Inputs : assets(customers data): profil, payment history, revenu, etc.

     2. GenAI : offer a risk scoring or recommandations to octroi

     3. Outputs : décision “Succed / Failed / Need extra informations” + synthetic explanation by IA

     4. Technical possible :

         1. Classification supervisée with a scoring model 

         2. Generation of explanatory text recommandations for decision makers

##### B - Fragilité Bancaire :

> GenAI POC idea :

    1. Inputs : indicateurs financiers (ratio de liquidité, capital, créances douteuses…)

    2. GenAI : génère un rapport de fragilité, alertes et scénarios de stress test

    3. Outputs :

        - Score de fragilité (faible / modéré / élevé)

        - Explanatory summary with main risk factors

    4. Technical possible :

        - Predictive analyze by ML for default risk 

        - Automated natural language report generation


# 2 - Procédure à suivre pour le lancement du POC

How do we start and build the POC step by step ? That is the question.
First you have to follow all these steps to reach the end.

#### 1 -) 

Follow my GitHub link: https://github.com/Arnaudguetch/GenAI_POC_Finance.git, copy and clone it into your folder. Then open the folder in Vscode.

#### 2 -)

Create a .env file at the root of the GenAI_POC_Finance folder in which you put this parameter : OPENAI_API_KEY="...." and save it, without this parameter the POC will not be able to launch.

If you don't have the key, you must create an OPENAI account and create a key that begins with sk-..... and put it in the .env.

#### 3 -)
Switch to one of the three branches, I recommend develop-branch or master then run : 
  
   - docker-compose build
   - docker-compose up -d

I forgot, you need to log into the Docker desktop first

Once all the images (seven images) are launched, log in to different applications to see the results : 

   - MLFLOW : localhost:8083
   - STREAMLIT : localhost:8501
   - JENKINS : localhost:8888

> 
  - On Jenkins, log in and fill in the parameters, then launch a build on a branch to see the progress of the POC builds.

  - Log in to MLFLOW to see the model created with its components

  - Log in to MLFLOW to see the model created with its components 
