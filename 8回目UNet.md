- 空のゲームオブジェクトを作成して、NetworkManagerとNetworkManagerHUDを追加
- プレイヤープレハブの作成
  - NetworkIdentityを追加
  - NetworkManagerの Spawn Info の Player Prefab欄に、プレイヤー用のゲームオブジェクトをドラッグ＆ドロップ
  - NetworkIdentityの Local Player Authority にチェックを入れて、ローカルで操作するように指定
- スクリプト作成
  - 以下を関数の最初に置くと、ローカルプレイヤーのみの処理に限定できる
```
if (!isLocalPlayer)
			return;
```
- 以下でローカルプレイヤー専用の初期設定がかける
```
    public override void OnStartLocalPlayer()
    {
        GetComponent<MeshRenderer>().material.color = Color.red;
    }
```

