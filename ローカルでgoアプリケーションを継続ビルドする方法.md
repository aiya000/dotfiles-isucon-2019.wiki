
1. goとwatchexecをローカルにインストール
1. `cp -r vender /tmp`
1. ```shell-session
   $ GOPATH=~/.tmp/isucon-app/go:/tmp/vendor watchexec --exts go -- 'echo start ; go build -v torb && echo end || notify-send error'
   ```
    - notify-sendはxorgの場合。その他は適宜変えてね :sunglasses:
