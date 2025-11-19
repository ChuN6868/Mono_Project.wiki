## 元の単体テストの内容はこっちに移してきていないのでいつか移す

ここでは初期生成時に10行目辺りに記載されている、TestBet.configureTestingModuleに新規で書くrovidersについてメモ。

## providers
下記のようにimportsの次の行に追記する。書く内容としては、おそらくtsファイルでinjectで書いたものがここで書く必要が出てくる。  
例として、app.tsでActivateRouteをinjectした際にspec.tsで何も書かないとエラーになった。
```code
imports: [HogeComponent],
providers: [
  { provide: HogeService, useValue: mockHogeService },
]
```