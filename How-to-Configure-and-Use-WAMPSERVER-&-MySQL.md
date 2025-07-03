# HOW TO SET UP SERVER ON YOUR LOCAL MACHINE
+ Download WAMPSERVER from this link [https://sourceforge.net/projects/wampserver/]
  + Follow the directions within the installation process. It might require you to download C++ distributables and other requirements as well. It will also require you to restart your computer before you can use WAMPSERVER.
+ Set up your SQL databases in WAMPSERVER
  + CRITICAL NOTE: You have to set this up first before you can proceed with the later instructions!
  + Download WAMPSERVER .exe files in your local device first.
  + ![image](https://github.com/user-attachments/assets/a7f9102c-01e2-418f-8814-5e2a9a1ca700)


# Bind your WAMPSERVER with NETBEANS (IDE and Code)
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