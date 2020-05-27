![Harmony Core Logo](images/logo.png)

# Test Traditional Bridge

## Start the Service

## Start Postman and Obtain an Access Token

Use existing `Authenticate and Get JWT` to get a token
Copy the token

## Create new Postman Collection

`Traditional Bridge Tests`
Edit collection and set Authorization to `Bearer Token` and paste in the JWT code.
Create variable 'ServerBaseUrl' and set to `https://localhost:8086`.
Click `Update` button to save and close dialog
Create new request `GetEnvironment`


## 