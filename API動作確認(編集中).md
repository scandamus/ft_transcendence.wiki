APIのURLを叩くと、ブラウザ上で動作確認のできるページが表示される

### 認証のないもの（`permission_classes = []`）

そのまま確認できる。

### 認証の必要なもの（permission_classes = [permissions.IsAuthenticated]`

拡張機能で認証情報を渡すと確認できる
1. ログイン
2. ブラウザのlocalstrageからaccesstokenをコピーしてくる
3. modheaderに設定
https://chromewebstore.google.com/detail/modheader-modify-http-hea/idgpnmonknjnojddfkpgkljpfnnfcklj 
※devToolだけでできないか探してみたけど、見つけられなかったです
