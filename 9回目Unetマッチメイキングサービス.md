Unityのマルチプレイヤー機能(UNET)を使って、簡単なマルチプレイヤーゲームを作り始めるまでの手順です。サーバーの特定には、Unityが提供しているマッチメイキングサービスを利用します。また、途中のコンテンツ作成はUnityの公式チュートリアルをそのまま利用します。

制約などについては[公式ページ](https://unity3d.com/jp/services/multiplayer)にて。

# プロジェクトの作成
- Unityを起動
- [NEW]を押す
- 適当な[Project name]を入力(unet-testなど)
- [Location]はすべて半角英数のフォルダー名の場所を選択(ドキュメントのUnity Projects推奨)
- [3D]にして、[Create project]を押す

# Unityのネットワークサービスにプロジェクトを登録する
- プロジェクトが起動したら、右上の方にあるクラウドアイコン(雲のマーク)をクリック
- [Services]パネルが開くので、[Select organization]をクリックして、自分のアカウントを選択する
- [Create]を押す
- 右上の[Go to Dashboard]を押すとブラウザが開いて、規約が表示されるので、画面下の[OK]を押す
  - 利用規約などです。2016/6/24現在、開発時は20CCU(Concurrent Users=同時ユーザー数)まで無料で利用できます
- [Max players per room ]欄に20を入力して[Save]


# NetworkManagerの作成
- http://docs.unity3d.com/ja/current/Manual/UNetSetup.html を参照して、[NetworkManager の設定]から[プレイヤープレハブの登録]までを一通り実装する
- 実行を開始して、[Enable Match Maker(M)]をクリック > [Create Internet Match]を押す。プレイヤー代わりのキューブが表示されれば成功

# プレイヤーの操作を実装
- 公式マニュアルの「プレイヤーを動かす（シングルプレイヤー）」を参照してプレイヤーを実装するが、以下を変更する
  - PlayerCubeに、[Add Component]>[Physics]>[Rigidbody]でリジッドボディを追加する
  - Rigidbodyの[Use Gravity]をはずす
  - スクリプトの中身を以下に変更
```
using UnityEngine;
using System.Collections;

public class PlayerMove : MonoBehaviour {
	public float SPEED = 6f;
	private Rigidbody rig = null;

	// Use this for initialization
	void Start () {
		rig = GetComponent<Rigidbody> ();
	}
	
	// Update is called once per frame
	void Update () {
		Vector3 move = Vector3.zero;
		move.x = Input.GetAxis ("Horizontal");
		move.z = Input.GetAxis ("Vertical");
		rig.velocity = move * SPEED;
	}
}
```

# 違うPC間でテスト
- 公式マニュアルの「クライアント上でプレイヤーの動きをテストする」を参照して、ビルドする
- ビルドしたexeファイルと、「ファイル名_Data」フォルダーをほかのPCにコピー
- 作業していたPCではUnityで開始して、[Enable Match Maker]>[Create Internet Match]を選択してマッチメーカーでゲーム開始
- コピー先のPCで、実行ファイルを起動して、[Enable Match Maker]>[Find Internet Match]>[Join Match:default]を押す
- しばらく待つと、接続が完了して、双方のPCにプレイヤーが表示される

この段階では操作をネットワーク対応させていないので、どちらのプレイヤーも同じ動きをして、ほかのPCには影響しない。

# プレイヤーの動きをネットワーク対応
- 公式マニュアルの「プレイヤーの動きをネットワーク化する」にしたがってネットワーク対応させる
  - 移動ルーチンが指し換わっているので注意。PlayerMoveスクリプトは以下のとおり
```
using UnityEngine;
using System.Collections;
using UnityEngine.Networking;

public class PlayerMove : NetworkBehaviour {
	public float SPEED = 6f;
	private Rigidbody rig = null;

	// Use this for initialization
	void Start () {
		rig = GetComponent<Rigidbody> ();
	}
	
	// Update is called once per frame
	void Update () {
		if (!isLocalPlayer) {
			return;
		}

		Vector3 move = Vector3.zero;
		move.x = Input.GetAxis ("Horizontal");
		move.z = Input.GetAxis ("Vertical");
		rig.velocity = move * SPEED;
	}
}
```
- できたら、[File]>[Build And Run]でリビルドして、改めて異なるPCからテストを実施


以上で動作確認完了。NetworkDiscoveryはセキュリティソフトにブロックされて、通信を許可できないと使えなかったが、マッチメイキングサービスはそのような制約に引っかからずに利用できた。同時接続数が20ユーザーまでなのと、開発時に特定のユニティアカウントが必要という制限があるが、その制限で問題がなければこれを採用すれば接続が簡単になる。

