### pprofとは
Go用プロファイリングツール  
実行時間を計測して処理の重い箇所を調べる

### コードの修正

ライブラリを追加
```
$ go get -u runtime/pprof
$ go get -u net/http/pprof
```

インポートに追加
```
import (
        ...
        ...
	_ "net/http/pprof"
)
```

メインに以下を追加
```
func main() {
	runtime.SetBlockProfileRate(1)
	runtime.SetMutexProfileFraction(1)
	go func() {
		log.Println(http.ListenAndServe("0.0.0.0:6060", nil))
	}()
```

ここまで来たらコードをプッシュして、本番でビルドする

### サーバ上での実行

サーバ上で動かすために以下をインストール
```
$ go get -u github.com/google/pprof
$ apt install graphviz
```

`1080`ポートを外部からアクセス可能にするために開ける

ベンチマークを回し以下のコマンドを実行する
```
$ go tool pprof -http=0.0.0.0:1080 /home/isucon/webapp/go/  http://localhost:6060/debug/pprof/profile
```

プロファイルできてから再度見る場合
```
$ go tool pprof -http=0.0.0.0:1080 /home/isucon/webapp/go/app /root/pprof/pprof.app.samples.cpu.007.pb.gz
```

実行が終了したら以下のURLで見る

```
http://xxx.xxx.xxx.xxx:1080/
```

※ポートの説明
- 1080:pprofを結果を外部から見るためのポート
- 6060:pprof自体たいにアクセスするためのポート(外部からアクセスしないので、開けなくよい)

### 参考サイト
https://medium.com/eureka-engineering/go%E8%A8%80%E8%AA%9E%E3%81%AE%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AA%E3%83%B3%E3%82%B0%E3%83%84%E3%83%BC%E3%83%AB-pprof%E3%81%AEweb-ui%E3%81%8C%E3%82%81%E3%81%A1%E3%82%83%E3%81%8F%E3%81%A1%E3%82%83%E4%BE%BF%E5%88%A9%E3%81%AA%E3%81%AE%E3%81%A7%E7%B4%B9%E4%BB%8B%E3%81%99%E3%82%8B-6a34a489c9ee
https://docs.google.com/presentation/d/1Fghxd31leQN2N2dW9h9D0KivPSSh-ROnzlsdqfsaGVw/edit#slide=id.g5d1243636a_1_5







