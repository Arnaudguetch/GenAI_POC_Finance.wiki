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

You have to follow my github link [!Github-Arnaud](link https://github.com/Arnaudguetch/GenAI_POC_Finance.git), copy  and clone it on your folder. Then open the folder on Vscode.