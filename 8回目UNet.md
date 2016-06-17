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
  - サーバーで管理したい体力の定義前に  [SyncVar] を追加
  - 変数を扱う場所で、 isServer　のチェックを入れる
- プレイヤーの復活処理は、サーバーで判定して、クライアントで実行される。 ClientRpc を利用
  - サーバーの処理内で、ClientRpc関数を呼び出す
  - ClientRpcは、全クライアントで実行される。操作しているプレイヤーのみ呼び出したい場合は、最初にローカルプレイヤーかを判定して処理する

## NPCの作成
- 敵を出現させる場所 EnemySpawner を作成する。これはサーバーのみにあればよい
  - NetworkIdentityを追加して、 Server Only にチェック。これで、クライアントに送信されなくなる
  - OnStartServer 関数に処理を書くと、サーバーが開始したときに実行したい処理がかける
  - 敵をInstantiateして、座標と向きを設定したら、NetworkServer.Spawn()する
- 敵を作成

## 初期座標の設定
- StartPosition用のゲームオブジェクトを作成して、StartPositionコンポーネントを追加
- NetworkManagerの Spawn Info で、 “Player Spawn Method” を “Round Robin” に変更
- 開始時の座標が、StartPositionのオブジェクト位置にプレイヤーごとに変更されて表示
- リスタート時は0,0,0のままなので、別途、コーディングが必要

# キャラクターの動きが荒い
## 原因
- NetworkTransformが座標でやりとりしているため
- 本来、動くものには物理シミュレーションを使わなくてもRigidbodyを入れるべき

## 解決策1
- 送られてくる座標に直接代入するのではなく、動きを補間して動かすように改める

## 解決策2
- 動きをRigidbodyに変更して、送信をRigidbodyに変更する
  - PlayerPrefabにRigidbodyを追加
  - Use Gravityをはずす
  - スクリプトのStartで、RigidbodyをGetComponentする
  - 移動には、translateではなく、 rigidbody の velocity を使う
  - NetworkTransformの Tranform Sync Mode を、 Sync Rigidbody 3Dに変更(Character Controllerを使っている場合はそちら)


# LocalDiscovery
LAN内で、お互いを探す。

- NetworkManagerHUDは不要
- 空のゲームオブジェクトを作成
- NetworkManagerとNetworkDiscoveryコンポーネントを追加
- Key欄を、アプリケーションが特定できるように独自の値に変更する
- 以降、 http://am1tanaka.hatenablog.com/entry/2015/10/09/005346 を参照
  - HUDを使わない場合は、サーバーは  StartAsServer() でサーバーモードとして起動させる
  - HUDを使わない場合は、クライアントは、  StartAsClient() で開始する

## 注意
- ファイアーウォールにUDP通信がブロックされると接続が成立しなくなる
- NetDriveにサーバーのIPアドレスを書いたテキストファイルを置いて、起動時にそれを読み込むコードを書くなどで対応可能
```
	public string serverPath = "\\\\path\\roomserver.txt";
	// Use this for initialization
	void Start () {
		string ip = File.ReadAllText (serverPath);
		GetComponent<NetworkManager> ().networkAddress = ip;
	}
	
```
