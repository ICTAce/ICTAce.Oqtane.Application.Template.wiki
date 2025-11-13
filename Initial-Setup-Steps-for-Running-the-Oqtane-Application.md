Follow these steps the first time you run the Oqtane application:

1. **Run the Server Project**  
   Start the **Server** project in the solution.

2. **Complete the Installation Wizard**  
   You will see the Oqtane installation wizard:  
   ![Installation Wizard](https://github.com/user-attachments/assets/546973c7-98b7-417a-bae7-856b09263387)

3. **Database Configuration**  
   Leave the database settings as they are. A new database will be created on your **LocalDB**.

4. **Application Administration**  
   Enter your preferred credentials, email, and full name for login.

5. **Select Site Template**  
   Choose **Empty Site Template**, as this instance is intended for testing your application.

6. **Login**  
   After installation, log in using the credentials you provided in Step 4.

7. **Add Your Module**  
   Click the gear icon in the top-right corner to open the **Control Panel**, then add your new module to the home page:  
   ![Control Panel](https://github.com/user-attachments/assets/fc8c4eef-111e-4111-ac8f-72f112dc2a58)

8. **Verify Functionality**  
   Add some sample data to ensure everything is working correctly:  
   ![Sample Data](https://github.com/user-attachments/assets/85643787-c9aa-4242-aadc-7761c497d60a)

9. **Sanitize `appsettings.json`**  
   The installation process adds development-specific values to `appsettings.json`. These should **not** be committed to the codebase.  
   Move them to **User Secrets** by right-clicking the **Server** project and selecting **Manage User Secrets**.

   Transfer the following keys from `appsettings.json` to your `secrets.json` file:

```json
{
  "Database:DefaultDBType": "Oqtane.Database.SqlServer.SqlServerDatabase, Oqtane.Server",
  "ConnectionStrings:DefaultConnection": "Data Source=(LocalDb)\\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\\Oqtane-202511101115.mdf;Initial Catalog=Oqtane-202511101115;Integrated Security=SSPI;Encrypt=false;",
  "InstallationId": "29529288-5f9b-4f24-a635-fa6582777fdc",
  "InstallationVersion": "6.2.1",
  "InstallationDate": "202511101117"
}
```
