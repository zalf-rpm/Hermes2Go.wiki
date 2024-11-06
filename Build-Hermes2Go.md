# Build Hermes2Go and Tools

Checkout, download or run this project in GitHub codespace.  
You need to have go 1.19 ([https://go.dev/](https://go.dev/)) or higher installed to compile the code 

## Hermes2go main 

**cd src/hermes2go**

on Linux run  
**sh build.sh**

on Windows run  
**.\build.cmd**

or use  
**go build**  

The prepared scripts(build.cmd/build.sh) will add the commit id from github as version number, 
which might be necessary to get reproducible results for publications.  

## Other tools 

switch to the folder of the tool  
**cd tool_folder**  
build it, optional you can give a name of your choosing  
**go build -o <tool_name>.exe**





