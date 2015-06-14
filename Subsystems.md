[Watch on YouTube](https://www.youtube.com/watch?v=L9JIVFR-AFc)

# Introduction
ゲームを作るときに、異なる種類のスクリプトをシステムとして分離することは良いプラクティスです。AimingSystem, AISystem, MovementSystemといった感じです。システムは、様々な処理をカプセル化しますが、簡単なインターフェースをゲームに公開します。uFrameでもこの仕組みが提供されており、ゲームの異なる部分をダイアグラムで分けることができます。uFrame1.5のSubsystemsではグローバルなElementのインスタンスも定義することができます。このチュートリアルでもそれについて説明しますが、まずは簡単なものから初めてみましょう。これは、ゲームのメインダイアグラムですが、uFrame1.5の機能を使っていないため散らかっている状態です。

![](http://i.imgur.com/Osi5AtW.png)

右クリックから"Add Subsystem"を選択できます。ここでは、代わりにショートカットCtrl+Alt+Uを使います。作成したSubsystemの名前をBuildingSystemにします。

![](http://i.imgur.com/LB5Uiig.png)

Subsystemの中はElementを追加することができます。BuildingManagerとMap, Buildingを作ってみます。ここでは適当にプロパティを作ってつなげてみしょう。

![](http://i.imgur.com/DFAYLL4.png)

メインダイアグラムにもどり、新しくSceneManagerを作りSubsystemをつなげてみましょう。ここではWhateverSceneManagerでBuildingSystemが動作するようにします。これで、シーンがロードされた時に、全ての必要なControllerやViewModelが生成されます。

![](http://i.imgur.com/fAzuPvo.png)

SceneManagerは一つのSubsystemしかリンクを繋ぐことができません。しかし、Building以外の処理をもたせると思われるので、BuildingGameSystemという別のSubsystemを作ります。

![](http://i.imgur.com/dUT88Gv.png)

BuildingGameSystemの中ではこのゲームロジックに関連するクラスを好きなように定義することができます。

![](http://i.imgur.com/GV4ffkB.png)

BuildingSystemを直接WhatweverSceneManagerに繋ぐのではなく代わりにBuildingGameSystemに繋ぎ、BuildingSystemがBuildingGameSystemの一部にし、BuildingGameSystemをWhateverSceneManagerにつなぎます。

![](http://i.imgur.com/Pz970Yw.png)

ここで素晴らしいのは、SceneManagerとは違いSubsystemには複数のSubsystemを繋げることができるという事です。ScoreSystemがBuildingGameに必要であれば、このように繋げる事ができます。

![](http://i.imgur.com/nxmxpXZ.png)

# External Subsystems
If you work in a team you’ll probably appreciate a new feature in 1.5 which allows you to define separated diagrams for draft Subsystems, Elements, and State machines.

![](http://i.imgur.com/zLqH13O.png)

[(Animated GIF)](http://i.imgur.com/YglJkPD.gifv)

So imagine another guy is working on a subsystem and you do not want to accidentally modify it. What we can do is we can go to our Scene Flow, click this guy here, and choose Create External Subsystem Graph. Then you can choose it here from the menu.

![](http://i.imgur.com/0z26ayY.png)

[(Animated GIF)](http://i.imgur.com/qEPLAKj.gifv)

This will bring you inside this Subsystem and you can only work here. I’m going to rename it to something sensible like SocialSystem. And this is probably going to have an Element called SocialManager.

![](http://i.imgur.com/nUqkD6S.png)

Now in the MainDiagram, I can refer to this Subsystem by right-clicking on the digram, selecting Show Item -> SocialSystem. You cannot modify or go inside of it, so it’s completely encapsulated. However, you can link this Subsystem to any other Subsystem.

![](http://i.imgur.com/OZoW2CE.png)
![](http://i.imgur.com/ivVNHOn.png)

# Registered Instances
uFrame1.4では、異なるシーンをまたいでグローバルなViewModelを持つ時に問題がありました。uFrame1.5では以下のようにすることで可能になります。BuildingSystemにあるBuildingManagerをゲーム内のグローバルなインスタンスにします。BuildingSystemを展開し"+"ボタンを押し、BuildingManagerを選択します。

![](http://i.imgur.com/0S4uhYm.png)

Save and Compileを実行するとBGameRootManagerはBuildingManagerへの参照を持つようになります。さらに、BuildingSystemとつながった全てのSubsystemのControllerでも同じように参照されるようになります。

![](http://i.imgur.com/TIYXU7v.png)

さらに、BuildingManagerのViewを定義しSave and Compileを実行します。Hierarchyで空のゲームオブジェクトを作り、BuildingManagerViewをアタッチします。するとインスペクタから"Use Registered BuildingManager Instance"というボタンが確認できます。これをクリックすると、このViewはBuildingManagerのGlobal Registered Instance(ViewModel)になります。

![](http://i.imgur.com/IiGVYiW.png)

ここでは、継承によりこの概念がどのように動くかを確認します。簡単なインターフェースを持ちabstractとして定義されているManagerの基底クラスがあると便利に使えます。他のSubsystemで実際の実装を記述するようにすれば、同じManagerでも異なるシーンの異なるSubsystemで違う実装を記述することができます。ゲームルールはこの良い例です。２番目のリンクを切って、別のSubsystemを作ってみましょう。

![](http://i.imgur.com/PMkf7rT.png)

新しく作ったSubsystemをModifiedBuildingSystemとしましょう。BuildingSystemをModifiedBuildingSystemにつなぎ、ModifiedBuildingSystemをBuildingGameSystemにつなぎます。

![](http://i.imgur.com/ihRcCb5.png)

ModifiedBuildingSystemの内部で、ModifiedBuildingManagerという新しいElementを作り、BuildManagerを継承するようにします。

![](http://i.imgur.com/chvALDF.png)

![](http://i.imgur.com/BVdScxX.png)

最後に、ModifiedBuildingSystemにModifiedBuildingManagerをRegistered Instanceとして追加します。ここでは、ModifiedBuildingManagerをBuildingSystemの登録名を一致するようにBuildingManagerに修正します。これでBuildingManagerをModifiedBuildingManagerでoverrideすることができます。

![](http://i.imgur.com/9pbZFwz.png)

WhateverSceneManagerは、ModifiedBuildingManagerで実装されたBuildingManagerを受け取ることができます。しかし、BuildingSystemを他のSceneManagerにつなげれば、BuildingManagerの基底クラス実装のRegistered Instanceで受け取ることができます。

![](http://i.imgur.com/G25rkwr.png)