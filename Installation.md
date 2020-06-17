# Installation

## 相依
首先要安裝 go 版本最少要 1.11
[install golang](https://www.google.com/search?q=ubuntu+install+golang)
```
sudo apt install  build-essential golang-goprotobuf-dev
```
## 環境變數
需要在環境變數設置，可以寫在 .bashrc 裡面或是邊一時再手動加上環境變數
``` 
export GO111MODULE=on
export GOPATH=$HOME/go
```

## 安裝
> 注意：這裡不用下載原始碼，go 會自己去 github 抓
```
go get -u github.com/ptt/pttweb
go get -u google.golang.org/grpc
go get -u github.com/golang/protobuf/{proto,protoc-gen-go}
sudo make -C $GOPATH/pkg/mod/github.com/ptt/pttweb*/proto
go get -u -t -f github.com/ptt/pttweb/...
```

## 大功告成
接下來就要去找 template file，這個 ptt 站方沒有公告我也沒有 QQ

## 參考 [https://wiki.gslin.org/index.php?title=PttWeb&variant=zh-tw](https://wiki.gslin.org/index.php?title=PttWeb&variant=zh-tw)