Quizler can be quickly and easily deployed to [Render](https://render.com) under their Free tier at no extra cost

Once you've created an account / logged into render click the "New +" button 

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/304fa316-433d-47c2-88c7-7827394d6323)

Then from the menu that appears select the "Web Service" option

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/19471270-0e45-4367-9085-500ff7866792)

After selecting the "Web Service" option you should be taken to the following page

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/08c60ce0-5e78-4bc3-a0ba-f33c96e6abb7)


Enter the GitHub url `https://github.com/jacobtread/Quizler-v2` and press continue

Here under the "Public Git repository" section enter the following URL: (This is the GitHub URL for the Quizler repository)

```
https://github.com/jacobtread/Quizler-v2
```

Once you've entered the link above press the "Continue" button 

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/8793470e-8d8f-436d-8bfd-7663113a2f71)

After pressing "Continue" you should see the following screen

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/80e156c5-cfeb-4624-a7e1-916c1783a844)

Enter a name for the service, you can also customize the Region here in order to have the server closer to you which is
ideal for the servers real-time nature

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/720c2d3e-e57f-4549-b986-f5ed47303926)

Make sure the Runtime is set to "Docker"

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/7b720879-a7c7-4f8f-85cd-9e11061df73c)

and make sure you use the Free instance type as Quizler requires very little resources to run so this is more than enough (It's also free)

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/6a2098a7-ea65-449f-84d5-365094dcb66e)

After you've filled out everything scroll to the bottom and push the "Create Web Service" button

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/1791191c-dbed-4551-83f7-7d879bfc4006)

Wait for it to build and deploy the docker image then you should see similar to this

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/1a17ecde-357e-4e0f-8f73-0e4de4389922)

Once render says the service is live you can visit it at the link render provides

![image](https://github.com/jacobtread/Quizler-v2/assets/33708767/c6b3e6df-9c53-4c85-bd16-55160686484c)


