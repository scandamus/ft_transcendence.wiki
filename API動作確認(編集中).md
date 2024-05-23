APIのURLを叩くと、ブラウザ上で動作確認のできるページが表示される

### 認証のないもの（`permission_classes = []`）

そのまま確認できる。

### 認証の必要なもの（permission_classes = [permissions.IsAuthenticated]`

拡張機能で認証情報を渡すと確認できる
1. ログインしてtoken発行（localstrageに自動で格納される）
2. accessTokenをコピー
chromeのdevTool => アプリケーション => ストレージ => ローカルストレージ  
キー: accessTokenに格納された値をコピー
3. modheaderに設定
https://chromewebstore.google.com/detail/modheader-modify-http-hea/idgpnmonknjnojddfkpgkljpfnnfcklj  
※devToolだけでできないか探してみたけど、見つけられなかったです  
request headersに下記を追加
```
Name: Authorization
Value: Bearer ${2で取得したaccessToken}
```