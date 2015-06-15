# Getting Started
これまでのUnity開発では、小さなものでもプロジェクトのコードを綺麗に保つことは困難でした。Asset Storeには素晴らしいツールがあり自由に使うことができますが、色々なツールを使いすぎるとComponentが絡まりあい悪夢のような状況になります。uFrameは、プロジェクトが成長しても異なる種類のロジックを違うカテゴリーに分離することでゲームロジックを綺麗に保ちます。例えば、Playerエレメントがゲームに存在するとすれば、uFrameではこのように表現します。

![](http://i.imgur.com/STK0vPd.png)

* ViewModel: The objects in your world, HPやコイン、XPなどのデータ構造を保持します。
* Controller: AddHealth(), RemoveConins(), AddXP()といったコマンドに対してゲーム/ロジックの処理を行います。
* View : ゲームオブジェクトによる見た目、サウンドの表現。ViewModelとバインドされ見た目やサウンドの表現をゲーム上で行います。

**ViewModel**と**Controller**はゲームの裏側で動きます。**ViewModel**と**Controller**には純粋なロジックが含まれ、シーン上で何が起こっているかについては感知しません。**View**はUnityのGameObjectでゲーム表現とデータの間をつなぎます。ViewModelとControllerは純粋なロジック、ViewはそれらのデータをUnityとつなぐということはuFrameを使う上で重要な考え方です。

![](http://i.imgur.com/6yd1htL.png)

# How the ViewModel, Controller, and View work together
![](http://i.imgur.com/0MShghM.png)

# Typical Flow
1. GameView : UIボタンがクリックされ、ExecutePlay()が呼ばれます。
2. GameViewModel : ExecutePlay()が呼ばれたことを確認し、GameControllerにどのようなロジックで処理するかを確認します。
3. GameController : Play(gameViewModel)を実行します。以下のような処理が考えられます。

    1. 新しいシーンをロードする。
    2. 他のコマンドを実行する
    3. AIPlayerViewModelsを生成し、gameViewModel.AIPlayersに追加する。
    4. Set the gameViewModel.State property to GameState.Playing, triggering any View collection, and triggering a possible CreateAIPlayersView() binding on the GameView, which invokes InstantiateView(aiPlayer)logic that may be binded to the gameViewModel.State property (ie.- UI transitions, HUD pop-ups, etc.)

4. GameController: やるべき処理がなくなると実行が完了します。ゲームロジックの実行により、ViewModelのプロパティが変更されたり新しくViewModelが生成されたりします(これによりバインディングされているViewで他の処理が実行されるかもしれません)

# Okay, I guess that makes sense, but...
**How do I execute commands?**

* ViewModelとControllerの内部からはthis.ExecuteCommand(vm.command[, arg])という形で実行します。
* Viewから、そのViewのViewModelコマンドを実行するには、this.ExecutePlay()やExecuteJump()といったように単純にthis.Execute{CommandName}([arg])という形で実行します。

**How do I access a view from a controller, to change sprites or meshes for example?**

* ControllerからViewにアクセスするべきではありません。ViewとControllerはお互いを知るべきではなく、ViewModelを通して間接的に相互作用するべきです。こうすることで、構造を綺麗に保ちお互いを壊し合いにくくなる傾向があります。

**How do I get a view from just a ViewModel?**

* MVVMパターンを壊すため、ViewModelでViewを参照するべきではありません。
* ViewModelはViewのことは直接的には全く気にせずデータだけに集中するべきであり、Viewがバインディングされていることも知るべきではありません。ViewModelはプロパティとアクション（コマンド）の組み合わせからなるオブジェクトとしてゲームエンジン外のデータ空間の存在として考えられるべきです。さらに、アクション（コマンド）を実行するときには、ViewModelは、ViewModel自身やその他のオブジェクトに対する必要な処理をControllerに任せます。