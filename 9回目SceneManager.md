https://docs.unity3d.com/ja/current/ScriptReference/SceneManagement.SceneManager.html

これまでのUnityのシーン管理は、シーンファイルを作成して、Application.LoadLevel()で切り替えていた。Unity5.3から、スクリプトからシーンを作成したり、複数のシーンを読み込むことが可能になったため、新しいシーン管理用のクラスであるSceneManagerが追加された。

シーン間でのパラメータの引渡しの問題は引き続き現状のままなので、プレイヤーが持っているアイテムリストやハイスコアといったシーンを跨いで残す必要があるパラメータは、シーンの移動があっても破棄されないゲームオブジェクトを作成したり、ゲーム管理用のクラスにstaticプロパティとして定義する。

SceneManagerの利用には、スクリプトに以下の宣言が必要。
```
using UnityEngine.SceneManagement;
```
- シーンの切り替え方は、`SceneManager.LoadScene("シーン名");`

