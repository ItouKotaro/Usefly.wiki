本ページはチュートリアルです  
概念と使用方法が書かれています

# GameObject
継承: Object  

ゲームを構成するためのオブジェクトです  
コンポーネントを複数持たせることができます  
  
終了時、シーン切り替え時に自動的に破棄されるため、自己で破棄する必要はないです  
破棄したい場合は Object::Destroy関数 を使用してください  

### 使い方
```cpp
// オブジェクトを生成する（名前: player  タグ: PLAYER）
GameObject* player = new GameObject("player", "PLAYER");

// ゲームオブジェクトにコンポーネントを追加する
player->AddComponent<Player>();  // プレイヤーコンポーネント
player->AddComponent<Camera>();  // カメラコンポーネント
```