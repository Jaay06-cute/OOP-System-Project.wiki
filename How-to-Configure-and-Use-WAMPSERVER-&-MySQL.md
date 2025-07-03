## HOW TO SET UP SERVER ON YOUR LOCAL MACHINE
+ Set up your SQL databases in WAMPSERVER
  + CRITICAL NOTE: You have to set this up first before you can proceed with the later instructions!
  + Before downloading WAMPSERVER, download the C++ distributables first. 
     + Download it in this link `https://wampserver.aviatechno.net/`
     + Scroll down the website until you can see this:
     + ![image](https://github.com/user-attachments/assets/d28313df-0630-4d80-b741-905fdac1cac8)
     + ![image](https://github.com/user-attachments/assets/9dec1a3f-8d23-4d12-8158-4479a357670f)
     + ![image](https://github.com/user-attachments/assets/634fcb2b-7f16-46ca-9b68-f739e925383b)
     + If you're successful with this, you can now download WAMPSERVER
  + Download WAMPSERVER .exe files in your local device first. Download WAMPSERVER from this link [https://sourceforge.net/projects/wampserver/]
  + ![image](https://github.com/user-attachments/assets/a7f9102c-01e2-418f-8814-5e2a9a1ca700)
  + ![image](https://github.com/user-attachments/assets/e6da5820-4990-49e4-a4ae-6bb22a2e731c)
  + ![image](https://github.com/user-attachments/assets/df9d4fc7-5535-48d9-9307-fd1a3e3d4ba9)
  + ![image](https://github.com/user-attachments/assets/2901d2a6-557f-48f7-92c2-2ad4dcac729b)
  + ![image](https://github.com/user-attachments/assets/3a951c86-dfd4-4041-830a-afe450e806fa)
  + ![image](https://github.com/user-attachments/assets/42a83bf7-f6e1-471d-a0fa-32de1006bd19)
  + ![image](https://github.com/user-attachments/assets/78eaf9d3-eaaa-4ec1-863a-b3799a508512)
  + ![image](https://github.com/user-attachments/assets/1b05a1d1-587c-4cfe-8a50-3b576f3592e6)
  + ![image](https://github.com/user-attachments/assets/4fc84f2f-88a3-43c3-80ae-664299df64cf)
  + ![image](https://github.com/user-attachments/assets/9df68357-f3c2-42a4-894b-3500e81780cf)
  + ![image](https://github.com/user-attachments/assets/ca462dc4-0fff-4087-bb54-0a8ba731c31d)
  + ![image](https://github.com/user-attachments/assets/8ff1f5fd-1769-4692-af6a-775f37ba0eec)
  + You should now be able to see WAMPSERVER downloaded. Let's try running WAMPSERVER.
  + ![image](https://github.com/user-attachments/assets/b7f07241-3402-484a-a05e-250523797cc6)
  + After running it, it will now automatically hide itself in the background. However, take note that it is still running.
  + ![image](https://github.com/user-attachments/assets/5b16585d-a21e-42e5-aaca-ce667987e682)
  + You can now call MySQL in the browser at this point. WAMPSERVER has now established a localhost in your device.
  + Go to this link to access your WAMPSERVER MySQL server: [http://localhost/phpmyadmin/index.php]
  + ![image](https://github.com/user-attachments/assets/d21078db-a859-43f8-b860-068007a70cda)
  + ![image](https://github.com/user-attachments/assets/c45ce2ff-11a3-45e0-bd1c-d3e249042ed2)

## Bind your WAMPSERVER with NETBEANS (IDE and Code)
  + Before you can use this, you need to have your MySQL configured. Use this YouTube link to learn more about localhost PhpMyAdmin [https://www.youtube.com/watch?app=desktop&v=tz5iWA9tbpE]
  + You can improve .sql files instead given that we have preconfigured files already. [TECHNICAL DEBT: create THIS!!!1]
  + Click [Services] > Databases
    + ![image](https://github.com/user-attachments/assets/009904ea-b0fc-4af7-815a-cfcce61ba618)
  +  Right click the [Databases] and then click [New Connection] to bind your recently downloaded WAMPSERVER into your NETBEANS
    + ![image](https://github.com/user-attachments/assets/de56d258-fbb3-43b2-88a1-bba5f0016d61)
  +  From [Driver] selection panel, choose the appropriate driver. In our case, it's the JBDC driver.
    +  ![image](https://github.com/user-attachments/assets/3296c6ce-024b-4caf-9e89-2cbe9aea05be)
    + If you don't see this JBDC driver in NETBEANS, then you should download it on your local machine. 
      + To do this, go this link [https://dev.mysql.com/downloads/connector/j/] and from the operating systems select [PLATFORM INDEPENDENT]
      + ![image](https://github.com/user-attachments/assets/35ee0993-807b-4aea-b3f5-9bd855c58298)
      + ![image](https://github.com/user-attachments/assets/519ef9d8-6723-4b4d-83db-6068681bc0c4)
      + ![image](https://github.com/user-attachments/assets/38e317d9-dc3f-4d8e-8360-990b374abfaa)
      + Extract the .zip file and you should be able to see this. Make sure to remember the address of your directory.
      + ![image](https://github.com/user-attachments/assets/d86731a2-7a7c-4cf5-b68c-fda3cffdada1)
      + Returning to our NETBEANS IDE, click the [Add] button to add your JDBC connector.
      + ![image](https://github.com/user-attachments/assets/ae0743f6-8d8a-4b38-91cf-b15d19821dbf)
      + Select your JDBC connect your JDBC connector where you have extracted the .zip file you downloaded earlier.
      + ![image](https://github.com/user-attachments/assets/5756dc06-d26c-4c8c-8dcc-5618e777d0e4)
      + With that, you should now be able to use the JDBC driver now.
      + ![image](https://github.com/user-attachments/assets/37513484-9f46-41d0-a3c4-c4aab64a1fb1)
      + Click [next].
      + ![image](https://github.com/user-attachments/assets/f970eee9-7477-4f52-9a52-ddc8a6966ae2)
      + You should now be able to see this. Given that we have not set these parameters in our WAMPSERVER MySQl SERVER, then this should stay as-is.
      + ![image](https://github.com/user-attachments/assets/07b9799b-ddc1-4149-a0cc-5aa32049ba9b)
      + Just skip this step. This is something to modify later when we need it. [NOTE: TECHNICAL DEBT!!!!!]
      + ![image](https://github.com/user-attachments/assets/3336b374-5c9f-4add-afc9-aa82c216c49f)
      + ![image](https://github.com/user-attachments/assets/c3d8d797-6ea7-4c21-b9e7-278df7cb7b68)
      + You should now be able to see this.
      + ![image](https://github.com/user-attachments/assets/c82655f1-db33-429c-b439-cd26e7991b90)
      + Check the next guide on how to use this and integrate with the app. 