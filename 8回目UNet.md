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
- 弾はRigidbodyの慣性で動かすので、発射後はネットワークで位置を更新する必要がない。よって、Send Rateを0にする
- 弾をNetworkManagerの Spawn Info の Registered Spawnable Prefabs に追加。ネットワーク上で生成するオブジェクトはすべてここに追加が必要
- 弾をネットワーク対応にするために、発射関数をCommand(サーバー上で呼び出されるコード)にする
- サーバー上でInstantiate()でインスタンスを生成して、速度などの初期値を設定終えたら、以下でクライアントに生成を送信する
```
		// クライアント上に弾を生成
		NetworkServer.Spawn(bullet);
```
- 弾はサーバー上に実態があるので、あたり判定などはサーバー上でのみ発生する。サーバー上でDestroyを行えばクライアントのものも連動して消える
- プレイヤーの体力が、正しくクライアント間でやりとりされている。暗黙に送るようになった？
  - やはりサーバー上で管理するようにする
  - Combatスクリプトに以下を変更
  - NetworkBehaviourに変更
