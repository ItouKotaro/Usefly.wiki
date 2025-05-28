本ページはチュートリアルです  
概念と使用方法が書かれています

# GameObject
継承: Object  

ゲームを構成するためのオブジェクトです  
コンポーネントを複数持たせることができます  
  
> 終了時、シーン切り替え時に自動的に破棄されるため、自己で破棄する必要はありません  
> 破棄したい場合は Object::Destroy関数 を使用してください  

```cpp
#include "components/3d/model.h"

// オブジェクトを生成する（名前: bench  タグ: PROP）
GameObject* model = new GameObject("bench", "PROP");

// ゲームオブジェクトにコンポーネントを追加する（3Dモデル）
player->AddComponent<Model>();
player->GetComponent<Model>()->Load("data\\MODEL\\bench.x");
```



# Component
継承: Object  

ゲームオブジェクトに機能を持たせるためのパーツです  
それぞれのイベントごとに実行するプログラムを書くことができます  

`GameObject::AddComponent<T>()` を使用してゲームオブジェクトにコンポーネントを追加できます

> 終了時、ゲームオブジェクト消滅時に自動的に破棄されるため、自己で破棄する必要はありません  
> 破棄したい場合は Object::Destroy関数 を使用してください  

```cpp
// オブジェクトを生成する
GameObject* object = new GameObject();

// コンポーネントを追加する
object->AddComponent<ComponentClass>();
```