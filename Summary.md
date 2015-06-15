
## ViewModel

* データを保持する
* Viewからコマンドの実行が呼び出されたらControllerに必要な処理実行させる（重いロジックはViewModelで処理しない）
* Viewとデータバインディングされるが、ViewModel内でViewは参照しない
* プロパティはPクラスとして保持される
* プロパティが変更されるとViewにイベントを投げる
* コレクションにアイテムが追加・削除されるとViewにイベントを投げる


* 基本的にControllerのCreate{ElementName}メソッドで生成＆初期化される
* 必要があればInitializeメソッドに初期化時の処理を記述できる
* コマンドの初期化や参照の紐付けなどを自分でやるのであれば、コンストラクタから生成することもできる。

**Computed Property**

* 別のプロパティに依存するプロパティ
* ViewModelにCompute{PropertyName}というメソッドが作られる
* 依存元のプロパティが変更されるとCompute{PropertyName}でプロパティが再計算される
* ViewModelの子エレメントのプロパティに依存させることもできる

**Scene Property**

* 通常のプロパティと同じように扱えるがViewで値の計算が行われるプロパティ
* 通常通りプロパティを定義し、プロパティからViewにコネクターをつなげることでScene Propertyになる
* ViewにCalculate{ScenePropertyName}というメソッドが作られる
* Update毎にCalculate{ScenePropertyName}が実行されプロパティが更新される
* Get{SceneProperty}Observableメソッドをオーバーライドし、Observable型を返すとUpdate毎に呼び出されるCalculate{ScenePropertyNameは使われずObservableのイベントで値が更新される。

**Collection**

**Reactive State Machine**

## Controller

* 基本的にViewModelと対になって作られる
* コマンド呼び出しによりゲームロジックを処理する
* ViewModelのデータを変更する。
* Viewは直接参照しない

## View

* Viewを生成し、エレメントとコネクターをつなげることでデータバインディングが可能になる
* Execute{CommandName}でコマンドを実行することが可能

**Bindings**

* Bindingsの+ボタンからプロパティを選択するとバインディングに対するハンドラーがViewに追加される

**ViewComponent**

## Scene Manager

* シーンの初期化処理を担当
* Subsystemを１つだけコネクターでつなげることが可能
* MonoBehaviourにアタッチし、インスペクタ上からGameManagerと紐付ける必要がある

## Game Manager

* DontDestroyOnLoadによりシーンをまたいで存在し続ける
* シーン毎にSceneManagerへの参照を持ち、シーンロード時にそのシーンのSceneManagerを使って初期化を始める

## Subsystems

**Inheritance**

* エレメント同士をコネクターでつなげるとViewModel, Controllerが継承される
* エレメントを継承しても、Viewは継承されないため、Viewを継承する場合は右クリックから継承するViewを選択する