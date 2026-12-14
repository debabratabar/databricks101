##### [Databricks-essentials](https://app.notion.com/p/Databricks-essentials-4349458fed6780c8ae8bfa8bf4a4010c?source=copy_link) 

## Steps to Start Practicing in databricks Free Env. 

1. create a resource group ( rg-dbk-learn )
2. Then create below resources 
    - storage account ( sadbklearn01 )
    - databricks workspace with hybrid ws type ( db-ws-01 )
    - access connecter for databricks ( ac-dbk-learn-01 )
    - key vault ( kv-dbk-learn-01 )
    - create an app in MS-entra ( app_db_conn )

3. add below details as a secrets for in key vault  app_db_conn 
    - app-db-conn-id ( app_id )
    - app-db-conn-ten-id ( tenent_id )
    - app-secret ( secret )

4. Add **storage blob data contributor**  to below 2 resources in storage account ( sadbklearn01 )
    - access connecter for databricks ( ac-dbk-learn-01 )
    - MS-entra app  ( app_db_conn )

5. Open Databricks to add key vault connecion , browse below url and add keyvault scope name and resource id 
    - url --> {databricks-ws-url}#secrets/createScope

6. 
