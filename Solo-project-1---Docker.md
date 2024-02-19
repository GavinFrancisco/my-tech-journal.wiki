# What is this project about?
In this project, we were given creative freedom and choose an image we wanted to create using Docker Compose. 
***

# Working notes

The image I am using is called busybox which is basically a command-line Linux box. The first step is to create a directory as it helps sort everything better for us in the future. Create one called busybox and cd into it. Now run `docker run -it --rm busybox` to get a feel for what busybox is. 

For this project, I am also using golang which will help us install and compress the files so they can be run. Install golang by simply doing `apt install golang`. Once installed we need to create two files, server.go and dockerfile. Copy the code below into each of the respected files.

dockefile
```
FROM busybox
COPY ./server /home/
CMD /home/server
```

server.go
```
package main

import (
	"fmt"
	"net/http"
)

func handler(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "Hello World!")
}

func main() {
	http.HandleFunc("/", handler)
	fmt.Println("Server running...")
	http.ListenAndServe(":8080", nil)
}
```

Once done and saved, run the command `GOOS=linux GOARCH=amd64 go build server.go`. This should create a new file called server. Now create the built with the command `docker build -t go-server .` and yes include that period, we need it for the default pathway to work. Now run the image with the command `docker run -p 8080:8080 --rm -it go-server` (NOTE this will not allow you to type any more commands till you stop the image). You should see a similar image to the one below

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/f60957cd-a193-494a-95f7-afe1e578796c)


***

# Problems and solutions
- Tomcat is a headache... especially considering I was setting up an Apache server for about 2 hours before I realized that was not what I was supposed to be doing.