# Background: 
In the Machine Learning Zoomcamp course conducted by Alexey Grigorev (https://github.com/alexeygrigorev/mlbookcamp-code/tree/master/course-zoomcamp) in Week/Session #5, it is required to deploy a web service which can accept user provided customer data nad using a trained ML model, predict whether the customer will churn or not.

For this, participants can either deploy the web service locally on their machine, inside a docker container on their machine, or in Cloud (AWS, Azure. Google etc.).

There is one more option that was suggested - which is using PythonAnywhere, which provides users to host python based web application for free. This option can especially be useful when working on the Project 1 as part of this course, and hence I thought of exploring this option and preparing this reference for others to follow if they wish to use this option.

#### 1. Signup
   
**a.** Go to PythonAnywhere website at https://www.pythonanywhere.com/ and click on **Pricing & signup**.

![image](https://user-images.githubusercontent.com/64817005/173408913-b5e75922-94d3-4258-94e9-9692e40462ab.png)

**b.** Click **Create a Beginner account** , then provide your details to get your account created.

![image](https://user-images.githubusercontent.com/64817005/173408932-4cfff4dd-a265-4ae8-a5cd-da922052b75a.png)

![image](https://user-images.githubusercontent.com/64817005/173408946-d30a25f9-34c9-4656-8874-c932966c7422.png)

![image](https://user-images.githubusercontent.com/64817005/173408971-eadf3668-b160-44cc-9e70-da90c3ca7d3e.png)

**c.** You will see a Warning to confirm you email. Confirm your email, login again and the Warning disappears.

You will see the PythonAnywhere Dashboard giving you a summary.

![image](https://user-images.githubusercontent.com/64817005/173409004-a75a097e-bdf8-4ba1-9602-d1b0e7b5990b.png)

---

#### 2. Prepare the environment

**a.** Many of the popular python libraries are pre-installed. You can check that by opening the Bash console. 

To open the Bash console, on the Dashboard page under Consoles, under New console click **$ Bash**. This will open the bash console on the underlying linux machine.
   
![image](https://user-images.githubusercontent.com/64817005/173409079-a0604ff4-5e3f-4aa3-9613-59e16da1baa3.png)
   
**b.** Type the command ```pip list``` to see the pre-installed python packages and their versions.
   
![image](https://user-images.githubusercontent.com/64817005/173409104-591bd0db-502e-47bb-91a0-db15c0b845f7.png)
   
**c.** For the Machine Learning Zoomcamp course Week#5, it is required to install scikit-learn version 1.0 and hence, you will need to upgrade the existing scikit-learn package.
    
*Note: PythonAnywhere also allows creating virtual environments, however when I tried using that and installed all the required packages in it, it was consuming some 380 MB of file space out of max 512 MB available for free account. Hence I do not recommend using that at the moment*
    
While in the Bash console, use the command
```bash
pip install --upgrade scikit-learn==1.0
```
    
![image](https://user-images.githubusercontent.com/64817005/173409154-4749719a-40e8-4eef-b5fb-e1368070d338.png)
    
The upgraded packages roughly takes some 110+ MB
    
![image](https://user-images.githubusercontent.com/64817005/173409247-cb609716-7257-425c-85ff-45dc10fdb153.png)
    

#### 3. Create/Deploy your Web App
 
**a.** Now you can create your Webapp (The free account allows deploying a single webapp). Click on **Web**, then click **+ Add a new web app**

![image](https://user-images.githubusercontent.com/64817005/173409268-61eb7519-2491-44a0-a023-680a97f2d8d0.png)
    
[![Create webapp](images/11-web-app-3.png)](https://github.com/nindate/ml-zoomcamp-exercises/blob/main/images/11-web-app-3.png)
    
**b.** Select **Flask**
    
![image](https://user-images.githubusercontent.com/64817005/173409358-110ae945-74be-49f2-8848-b650a68e9aef.png)
    
**c.** Then, select **Python 3.8**
    
![image](https://user-images.githubusercontent.com/64817005/173409386-56037da4-fdb2-41aa-83e5-e23c55db7073.png)
    
**d.** You can now accept the default path and filename for the python code for flask app (I chose default), or you can provide details as per your preference.
    
![image](https://user-images.githubusercontent.com/64817005/173409420-0bca803b-ad75-40ed-99e2-3a3aa745bbf6.png)
    
**e.** Your web app is now deployed and active (with a default code). For the free account, to keep your web app active, you need to click the **Run until 3 months from today** atleast once before the 3 months expire.
   
Make a note of the URL for your web app (this is typically https://yourid.pythonanywhere.com)
    
![image](https://user-images.githubusercontent.com/64817005/173409457-f461333c-a09b-4f92-a7d3-0dd149cc28ba.png)
    
**f.** Test the sample web app (with the default code). Open a tab in your browser and paste your web app URL
   
![image](https://user-images.githubusercontent.com/64817005/173409481-c9862aa0-0fcf-42e5-a429-49db1966d2a5.png)
   
To view/edit the default code, go to Files and navigate to the appropriate file in the path (if you chose the default then it is mysite/flask_app.py)
   
![image](https://user-images.githubusercontent.com/64817005/173409497-8e663924-c960-4518-92dd-21f1bf67967c.png)
   
![image](https://user-images.githubusercontent.com/64817005/173409532-9a7fc83f-da82-418b-9758-130c2e2a63c6.png)
   
![image](https://user-images.githubusercontent.com/64817005/173409561-5c506c06-c823-4aeb-b3f5-d6d7d0dd47d5.png)
   
**g.** Now edit the default code and update it with appropriate code for your task, click on **Save**.
 
![image](https://user-images.githubusercontent.com/64817005/173409599-3ec07c78-baae-4659-8eb9-57e61d94c7e0.png)
 
**h.** Click ![reload](images/21-reload-web-app-14.png) to reload the web app from the code you updated and saved.

#### 4. Upload ML model files (if/as applicable)

Upload any ML model files (e.g. the dv.bin for the DictVectorizer and model1.bin for the LogisticRegression trained model - as per homework for ML Zoomcamp course Week#5)

Click on **Files**, go to the path where the python code for ther web has been deployed (in this example - mysite), click **Upload a file** and upload your model file(s) as applicable.

![image](https://user-images.githubusercontent.com/64817005/173409623-340b0eef-2746-4a01-8613-1450ee15258f.png)

#### 5. Test your Web App
 
You can now test whether your Web App is running successfully (now being hosted on PythonAnywhere). From your local machine (or from anywhere, where you have python installed, requests package installed and having internet access) execute the code to test your Web App.
 
Below is sample test scenario for the homework of Week5 of ML Zoomcamp course.
 
![image](https://user-images.githubusercontent.com/64817005/173409657-81fd7fdf-b945-4c4a-992a-83572dbf85b3.png)
