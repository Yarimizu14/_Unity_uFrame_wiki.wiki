## Overview
So when you are working with uFrame you have 2 main scenarios:

### Scene First
この方法は、Viewがアタッチされたプレハブがシーン上に最初から配置されている時に使える方法です（？）。一般的に、この場合uFrameはViewでViewModelの値を生成します。ViewModelの初期化はViewのInitializeViewModelメソッドで実行されます。

```
    protected override void InitializeViewModel(ViewModel viewModel)
    {
        base.InitializeViewModel(viewModel);
        // Put your viewModel.Stuff = Something; in here
    }
```

Scene Firstは、データ主導ではなくViewにViewModelの責任を持たせてしまうという混乱が生じるため殆どの場合良い方法ではありません。しかし、この方法はViewが生成される場所などを心配をする必要がなく、プレハブをシーンに配置するだけで始められるため、簡単な初期化方法です。

### Code First
この方法は、最初にViewModelを作成し、Viewを初期化して配置するため少し複雑な方法です。この方法は、データ主導であり、ViewModelの管理がより簡単になります。

通常、この方法ではSceneManagerがシーンへのオブジェクト追加処理のエントリーポイントを持ち、好きなように複雑な処理を追加することができます, i.e having custom objects in the scene which should house certain instances, or doing different view creations for different configurations of view models etc.

SceneManagerクラスの`OnLoaded`に初期化ロジックを書く方法がCodeFirstの通常の方法です。ここではSceneとシーンに依存するオブジェクトがロードされているため（？）、必要なだけシーンにオブジェクトを追加していくことができます。ほとんどの場合、`var viewModel = MyViewModelController.CreateMyViewModel()`という風にControllerを使ってViewModelを初期化します。次に、どのようにViewを生成するかを考えます。

#### When using prefab views
プレハブのViewを使う時、uFrameがプレハブを配置します。PlayerViewModelと呼ばれるViewModelがあるとすると、uFrameはResourcesフォルダ内から"Player"という名前のプレハブを見つけ（？）、`InstantiateView(myViewModel)`メソッドでViewを生成します。以下のようにすることで、プレハブを指定することもできます。

```
var prefab = (GameObject) Resources.Load("SomeFolderWithinResources/SomeOtherFolderIfNeeded/PlayerViewPrefab");
var specificView = InstantiateView(prefab, viewModel);
```

ViewModelと一緒にViewを作ることで、ViewModelの情報から簡単にプレハブを変えることができます。ViewModelの情報から敵のタイプを変更する場合が良い例です。ViewModelに敵タイプのenumを持たせ、enumの値によってSoldierPrefab, WraithPrefab, VillagerPrefabなどの異なるプレハブでViewを作成することができます。

また、１つのViewModelから複数のViewを作成することもできます。アバターView（プレイヤーが動かす3Dモデル）とHUBView（HP, スタミナ、魔力の表示）を表示させたい時でも、同じViewModelから両方のViewを生成し好きな場所に表示させることができます。複雑なViewを作成する場合や１つのViewModelから複数のViewを作成する場合への対応が簡単であることがCodeFirstが好まれる理由です（？）。
このような処理をSceneFirstで行う場合は、より複雑なmodel resolvingをしない限り難しくなります（？）。

#### When not using prefab views
InstantiateViewメソッドを呼び出し、シーンにデフォルトのViewオブジェクトを作成するだけなので、プレハブを使わない方法は非常に簡単です。オブジェクトを作成した後、子GameObjectの配置など、スクリプトから好きなようにGameObjectを変更することでどのようにでもViewを表現できます。