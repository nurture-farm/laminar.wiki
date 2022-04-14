## This guide provides you with the class diagram of Laminar
![image](https://user-images.githubusercontent.com/67927586/163363190-271670ed-bc1c-4770-9c1b-ee5514852521.png)

# About the modulues
## laminar-grpc
It is the backend and responsible for generating your gRPC microservice in GoLang using using your input files.
## laminar-web
This is responsible for getting the input files from the user and using laminar-grpc to generate the microservice, zipping it and finally user downloads it