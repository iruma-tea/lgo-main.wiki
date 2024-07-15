# 1. Go環境のセットアップ

## 1.1. go run 
```
(ex)
go run hello.go
```
1. go run でバイナリファイルがビルドされ一時ディレクトリに置かれる
2. そのファイルを実行する
3. プログラムの終了後、そのファイルが削除される

## 1.2. go build
再利用できるように実行形式のバイナリを作成したいときは、go buildを使う。
```
(ex)
go build hello.go
```

## 1.3. go mod
ある程度の規模のプロジェクトになるとGoの「モジュール」を使用する。   
まずは、プロジェクトのディレクトリを作成、そこに移動して、go modコマンドを実行してモジュールを初期化する。   
以下はhello-worldプロジェクトを作成する例である。
```
(ex)
mkdir hello-world
cd hello-world
go mod init hello-world
```
```
(ex)
go mod tidy
go build
./hello-world
```

## 1.3.4. go install
Goのプログラムは、コンパイルされたバイナリの実行形式が配布されている場合もあるが、   
ソースが公開されていて、それを**go install**コマンドでインストールできる場合もある。

```
(ex)
go install github.com/rakyll/hey@latest
```