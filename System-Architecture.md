# Storehouse consists in 4 parts:
1. HTTP server with routes
2. Logic controller
3. Storage Manager
4. Web hooks

## HTTP server with routes
Routes:
- POST /file_upload = package upload (auth required)
- GET /simple = package index html template
- GET /simple/<project-name> = package details
- DELETE /simple/<project-name>/<version> (auth required) = remove one package version

## Logic controller
Here is the place where the decision are made.
### Flows:
#### 1. Upload package
Package received in endpoint -> call web-hook for auth   
-> if user is auth -> unpack -> check pkg info -> call pkg info web-hook ->


   ->


-> if user not auth -> return error

