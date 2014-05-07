# install golang

install golang and set GOPATH

# install revel
* go get github.com/revel/revel
* go get github.com/revel/cmd/revel

# get leanote
* go get github.com/leanote/leanote/app

# build/run leanote via revel

now you can modify leanote source and build/run with revel

```
revel run github.com/leanote/leanote
```

# develop leanote with eclipse

firstly, you must install goclipse plugin.

leanote is already a eclipse project, just import it to eclipse to modify it.

tips: you may make a link leanote/src to leanote/app. src is goclipse's default source code directory. 
