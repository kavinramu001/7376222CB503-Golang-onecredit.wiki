Welcome to the 7376222CB503-Golang-onecredit wiki!


Created an account in GitHub, LinkedIn & DockerHub with My personal mail ID

Created a repo with a name called "7376222CB503-GoLang-oneCredit"

- Installed VSCode 
- Installed Golang and checked the version 
- typed "go version" in the terminal 
- Installed the Go extension in VSCode

- Installed Docker Desktop 
![Screenshot 2024-05-05 140633](https://github.com/kavinramu001/7376222CB503-Golang-onecredit/assets/168945159/4a60a35c-5821-4d73-bf17-74fbf3258c2d)

- Installed Postman 

![Screenshot 2024-05-05 114802](https://github.com/kavinramu001/7376222CB503-Golang-onecredit/assets/168945159/db746fd6-2191-4571-b54c-4870df519f04)

first of all, just create a directory named http, 
then create the go.mod using 
the command "go mod init hellogohttp/m/v2"
now the go.mod file will be created

then create a main.go file 
inside that Declare the package name

"package main"

then import the necessary packages

import (
 "fmt"
 "log"
 "net/http"
)

create the main function inside that write the routes to the 
endpoints like "/","/name","/regnumber","/department","/color"

and then check for the error if there is no error then 
it proceeds to run the server


func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello World!")
	})

	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "My name is Kavin!")
	})
	http.HandleFunc("/regnumber", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376222CB503")
	})
	http.HandleFunc("/department", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "CSBS")
	})
	http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "🤍White🤍")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}




here i tested this http server code in browser for the endpoint name
![Screenshot 2024-05-05 114815](https://github.com/kavinramu001/7376222CB503-Golang-onecredit/assets/168945159/de6b5896-207d-42ba-b606-2f742814807c)


# Docker 

- Docker version
![Screenshot 2024-05-05 145946](https://github.com/kavinramu001/7376222CB503-Golang-onecredit/assets/168945159/034c00b9-399f-49b9-be43-342a09a6c8e0)
 Dockerfile
![Screenshot 2024-05-05 150603](https://github.com/kavinramu001/7376222CB503-Golang-onecredit/assets/168945159/bc95f29e-406a-4e22-b845-ff9146717ccc)
Dockerfile-multistage
![Screenshot 2024-05-05 152538](https://github.com/kavinramu001/7376222CB503-Golang-onecredit/assets/168945159/87bd0ac5-80f5-4c46-9c75-ab2af0f79c91)

Reduced the size of docker image and pushed in the docker hub
![docker](https://github.com/kavinramu001/7376222CB503-Golang-onecredit/assets/168945159/4aab6092-b9a7-4604-9f38-587b562f4b71)
