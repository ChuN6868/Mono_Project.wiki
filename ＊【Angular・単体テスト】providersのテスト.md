[Angular目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91%E7%9B%AE%E6%AC%A1)

---

## 元の単体テストの内容はこっちに移してきていないのでいつか移す

ここでは初期生成時に10行目辺りに記載されている、TestBet.configureTestingModuleに新規で書くprovidersについてメモ。

## providers
下記のようにimportsの次の行に追記する。書く内容としては、おそらくtsファイルでinjectで書いたものがここで書く必要が出てくる。  
例として、app.tsでActivateRouteをinjectした際にspec.tsで何も書かないとエラーになった。
```code
imports: [HogeComponent],
providers: [
  { provide: HogeService, useValue: mockHogeService },
]
```