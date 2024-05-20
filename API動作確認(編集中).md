APIのURLを叩くと、ブラウザ上で動作確認のできるページが表示される

認証のないもの（`permission_classes = []`）はそのまま確認できる。
`permission_classes = [permissions.IsAuthenticated]`は拡張機能で認証情報を渡すと確認できる

https://chromewebstore.google.com/detail/modheader-modify-http-hea/idgpnmonknjnojddfkpgkljpfnnfcklj
※devToolだけでできないか探してみたけど、見つけられなかったです
