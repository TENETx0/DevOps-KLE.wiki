## 19CB0XH - BUILDING MICROSERVICES USING GO DAY 1

  # Environment Setup 
  
### 1) Docker Installation

Step 1:

> Download Docker From the Official Website

Download link: [Docker Download](https://docs.docker.com/desktop/install/windows-install/ )

<img width="936" alt="1" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/095276d9-57b9-4992-b569-f3b3d61ab953">


Step 2:

> Run the Installation 

A Restart is required after the installation process, This restart is not harmful to your system, Because the restart ensures System Configuration Changes, Performance Optimization, Service Initialization, etc...
 

![2](https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/efd86fc3-41ea-4158-a72f-6ff2ee11393e)

 
Step 3:

> Sign up for Docker

Use Your Google account to sign up for Docker  


<img width="960" alt="3" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/0ff18365-340a-4688-8ba6-c881b596d45e">

Docker is successfully installed in your Computer 
 

***

### 2) Postman Installation

Step 1:

> Downloading Postman 

Postman Download Link: [Postman Download](https://www.postman.com/downloads/)

Step 2:

> Postman Installation 

After installing Postman Signup with your Google account we're Good to go


<img width="960" alt="8" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/e58ce40e-8db8-49f9-88b1-be92e471e7e0">




### 3) Postman Installation error

I would recommend to Reinstall the software in case of getting errors while installation also Look into your Ram space and OS Updates for a Error free environment 

![err](https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/b41d0aef-0b9d-4ecd-a4ed-be53da06413e)




***


### 4) Installing GO Extension 

Step 1 : 

> Check If the VS Code is installed in your System 

You can download VS Code By navigating to this URL: [Download VS Code](https://code.visualstudio.com/download)


Step 2 : 

> Open VS Code and Click the Extensions icon highlighted in the Below Image 


<img width="960" alt="5" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/07217c32-f15e-456c-ba51-7f4288c6f86a">

Step 3 :
 
> Search "GO" 


<img width="683" alt="6" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/f07e58fd-b818-40a8-ab2e-5c884c758d78">

Step 4 : 

> Install The GO Extension 


<img width="960" alt="7" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/1da2839e-26e0-479f-9081-f12506e5837e">


 We have installed the go extension and are good to go with it



***


### 5) Installing Golang 

> Download and Install Golang 

Golang Download URL: [Download GO](https://go.dev/dl/)

![9](https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/5dc19c79-44ac-46ee-936c-461bf329d265)

Complete the installation process 

***

### 6) Checking the GO version 

After Installing Golang You may check the version of the Software by typing "go version" in your CMD

<img width="561" alt="4" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/930719e9-0de3-494d-9232-87ef316ab7bf">


***

## 19CB0XH - BUILDING MICROSERVICES USING GO DAY 2

  
### 1) Starting HTTP Server :

Step 1: Create a new Directory and 

Step 2: Create a new file and Name it as "**Main.go**"

Step 3 :  Paste the code into the **Main.go**

```package main
import (### 
	"fmt"
	"log"
	"net/http"
)
func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		switch r.URL.Path {
		case "/hello":
			fmt.Fprintf(w, "Hello, World!")
		case "/name":
			fmt.Fprintf(w, "TENET")
		case "/RegNumber":
			fmt.Fprintf(w, "7376211CS216")
		case "/Department":
			fmt.Fprintf(w, "Computer Science and Engineering")
		case "/Color":
			fmt.Fprintf(w, "Black")
		default:
			http.NotFound(w, r)
		}
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/hello\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}}
```


Step 4: Create a Go. Mod file 


<img width="960" alt="go mod file" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/b3efbe59-94f5-49c4-ae62-ec9714025c35">

Step 5:

> Enter the "**go run main.go**" command to start the Local Host

<img width="960" alt="localhost" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/6b78bf98-1aa6-4ce8-a89e-416257fef0d3">

You can see the Localhost Working successfully!

***

### 2) Working with Postman :

> You can past the link of the localhost and look over the HTTP server you've Hosted
 
<img width="960" alt="POST" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/872b1bb7-5871-48d1-a446-1e7acda78ed9">

***

### 3) Working with Docker :

> Use Terminal/CMD for executing these commands 

1)docker pull nginx
2)docker run -idt nginx
3)docker ps 


<img width="960" alt="docs cmd" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/1b0ba1db-ce47-4c4c-91ad-19f3acd773aa">


> Create a file named "Dockerfile" in the Directory that you've been created and paste the code below
```
# Create build stage based on buster image
FROM golang:1.16-buster AS builder
# Create working directory under /app
WORKDIR /app
# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./
# Install any required modules
RUN go mod download
# Copy over Go source code
COPY *.go ./
# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http
# Make sure to expose the port the HTTP server is using
EXPOSE 8080
# Run the app binary when we run the container
ENTRYPOINT ["/hello_go_http"] 
```

> After finishing up with Docker, Open the Docker desktop and Run before executing the code  

> docker build. -t Docker_Username/filename


 
<img width="960" alt="old doc" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/65588705-1446-4a36-b021-1df9445df7ad">



> If you get any error Regarding the Version please go to the Go.mod file and Update the specific version required  

 
<img width="960" alt="dockerrr" src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/59a631a6-9fa2-4844-ba52-83d4d709c8ae">

You can see the image that has been Uploaded  in the Docker but there is a notable thing visible, It's the space occupied by the file to optimize this follow the Next Steps for the further dive 

> Rename the current Docker file as **Dockerfile-old**

> Create a New docker file as **Dockerfile** 

> Paste the Following code in the Dockefile which you've Created 

``` 

FROM golang:1.16-buster AS builder

WORKDIR /app

COPY go.* ./

RUN go mod download

COPY *.go ./

RUN go build -o /hello_go_http
# Create a new release build stage
FROM gcr.io/distroless/base-debian10

# Set the working directory to the root directory path
WORKDIR /

# Copy over the binary built from the previous stage
COPY --from=builder /hello_go_http /hello_go_http

EXPOSE 8080

ENTRYPOINT ["/hello_go_http"]

```

>Then Run this command - docker build . -t Docker_username/filename-multistage

<img width="960" alt="multi " src="https://github.com/TENET-MK/7376211CS216-GoLang-1Credit/assets/115718903/46293e7f-f0ae-4fde-bc5d-147d515605c3">


Now you can see it has a reasonable space and we're good to go

