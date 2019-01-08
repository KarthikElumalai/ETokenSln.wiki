1.	Patient visit the hospital for the first time, see the advertisement board in the hospital about the app they are using.
         Example:
                                 In this hospital (ponmalligai hospital), we are using the app called “MyHealthSaver” which available at google store, IF you interested you can download. It will help to generate a token and save your Electronic health Records.
2.	Patient like that info and download the app from the google store.
3.	App downloaded and installed succefullly in the patients mobile
4.	User open the App and as a first screen app ask two details Name and Phone number
              Ex:            
             Enter your Phone No: 9600xxxxxx
             Enter your Name: Karthik

                         Diagram 1 will come here
                
5.	User Entered those details and click “Connect Button”
6.	Then the App show the Home Page, with the welcome message and token generation Section alone.
                      Diagram 2 will come here
7.	Token generation section will show the page with current details like what will be my token , and what is the current token is going on, and what is the estimate time and one yes/No Dialog button like below.
                                          
                                           Ex: 

Patient ID:  96001xxxxx
Patient Name: Karthik Elumalai
Last Visited Date: None
Your Historical/Legacy Details: Not Available
Today Patient Visited Token No is: 0
You’re Token No: 10
Estimated Time is: 100 minutes

Do you like to generate a Token   :  yes No?

Diagram 3
8.	If the user click “yes” then app generate the token and most importantly show the additional section called “Upload Document”.
IF the User click “No”, Nothing will happen and it will simply show the home page .
       Note :Diagram 4 will come here

9.	In the Upload Section , the link will be shown with the text of the date token was generated    Ex.
                                      My Last Visited Details:
                                           01/01/2018
                                            05/07/2018
                                             10/09/2018
10.	Then the patient will click any of the link that he like to upload the document for that date visited
11.	Let say in the above user click 01/01/2018 then our app will redirect to the document_upload page where they will see one button called “Click Me to upload”
12.	When the patient click that , it will open their smart phone camera automatically with the options in the below “SAVE” and “Cancel”
      Digram should come
13.	1. If the patient click “save” it will  take a picture and prompt for name of the picture.
2. If the patient click cancel,it will close the camera and show the upload document page
   14. Assume that user click the save and now it showing the prompt for the name, then the user will give name called “Prescription Sheet” . Then app will load some time and save the data into database and show the message to the patient your record saved succefullly. 
15. Then it will show the upload document page, this time if user again click the date “01/01/2018” . Then app will actual show the name of the documents upload.
16. If the user click any of the name Let say “Prescription sheet” , then it will actually show that image taken  by the patient. 
17. Now Patient can Zoom it, download and many more options he can do with that image.
18. Then it will exit button in the below, if user click that, it will show the home page of the app
19. Finally, it will show the section as per their visit, if the patient is new it will show one section called token generation or it will show two section called “Upload document”
20 .That’s the flow of the patient, in the same way we can write about the flow of hospital administrator, who is actually updating the current token 

