[Watch on YouTube](https://www.youtube.com/watch?v=P4BX0SI9wBk)

# Introduction
ViewはMVVMパターンに属するオブジェクトでデータ表示を担当します。全てのViewには対応するViewModelが必要となります。ViewModelのデータの変更に応じて処理を行います。ViewとViewModelはデータバインディングとコマンドにより処理を伝達し合います。



# Defining a View
Viewを定義するには、対応させたいElementのダイアグラム上でダブルクリックし"Add View"を選択します。新しい Viewが作成され、名前を変更できます。また１つのElementに対して複数のViewを定義することが可能です。



ViewはMonoBehaviourであるため、"Save and Compile"を実行した後、Hierarchyに空のGameObjectを作成しスクリプトをアタッチする必要があります。



# Using Bindings
この例では、SpriteRendererを持つPlayerAvatarViewを使います。Viewは、データの表示を担当するオブジェクトであるため、データが変わると表示も対応して更新しなければなりません。そのため、Viewがデータの更新を受け取る標準的な方法が必要になります。uFrameではデータバインディングを使って、データの変更を通知し表示を更新するようにしています。



ダイアグラム上でViewを作成し展開すると、Bindingsに'+'ボタンがあります。これをクリックすると、バインディング可能なデータの一覧が表示されます。ここで、ViewModelのプロパティ、コレクション、コマンドをどれでもバインディング可能ですが、それぞれ方法が異なります。例えば、普通のプロパティをバインディングすると、プロパティに対応する単純なハンドラーが生成されます。ここでは、Conditionプロパティをバインディングして、Save and Compileしてみましょう。



生成されたコードを見てみましょう。PlayerAvatarViewクラスにCondtionChangedメソッド（ハンドラー）が追加されていることが分かります。このメソッドはViewModelのConditionプロパティが変更されるたびに実行されます。



このハンドラーで使うSpriteRendererをキャッシュするコードを追加してみましょう。Awakeメソッドをoverrideしてハンドラーで使うコンポーネントをキャッシュしていきます。これでこのメソッドに表示の更新メソッドを簡単に追加すしていくことができます。このConditionの値によって表示を切り替えるラベルを追加します。ConditionがAliveの時にはラベルの色を緑に設定し、Deadの時は赤に切り替えるようにします。



シーンに戻ってPlayボタンを押してみましょう。ConditionがAliveになっているため、緑が表示されていることが分かります。インスペクタからConditionを変えると色が変わるため、ハンドラーが動いていることが分かります。



# Using Commands
ViewModelからViewに変更を伝える方法はわかりました。しかし、ViewからViewModelにはどのように変更を伝えるのでしょう。この実装を行うためにはマンドを使います。Dieボタンを追加するコードを追加します。ダイアグラム上でDieというコマンドを追加しているため、ViewにはExecuteDieというメソッドが生成されています。Viewでは、ViewがバインディングされているViewModelのコマンドを実行する以上のことはしません。



ここでPlayerControllerのDieメソッドをoverrideし、ConditionをDieにします。シーンに戻って実行してみましょう。ボタンをクリックすると、Conditionが変わっていることが分かります。



# Using View Components
View Components serve to make your View modular. They are MonoBehaviours, so you can drop them as simple scripts and you can reference them from your View. View Components allow you to easily swap implementations for different parts of your View.



To define a View Component, you right-click on the diagram and select Add View Component. You can then link your View to this View Component. And of course, you can change the name. And after you Save and Compile you can drop this component to the same game object with the View.



Now in the PlayerAvatarView, at any point you can reference MyComponent. And in MyComponent class, you can design this component, and you can do anything you want and here you provide some implementations for specific parts of your View, and then, in the main View, you can use it.