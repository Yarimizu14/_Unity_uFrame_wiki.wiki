[Watch on YouTube](www.youtube.com/watch?feature=player_embedded&v=5jcM4isMZmc)

# Introduction
SceneMangerは自動で実行されるオブジェクトです。SceneManagerが設定されているシーンがロードされるたびに、uFrameはすべてのオブジェクトがロードされ動く状態になっていることを保証します。
さらに、uFrameはシーン遷移の仕組みを提供し、ロードされるシーンやSceneMangerでどのように初期化が行われるかを設定することができます。さらに、SceneMangerはローディング中にどのようなロジックを実行するかを設定することもできます。SceneManagerはオブジェクト生成の手順や保存されている状態の読み込みを設定するオブジェクトです。

# Defining a Scene Manager
SceneManagerを定義するためには、そのシーンで使用するSubSystemが定義されている全体ダイアグラムにScenManagerを配置する必要があります。ダブルクリックで"Add Scene Manager"を実行し、名前を変更します。SceneManagerを動作させるためには、SubsystemをSceneManagerを紐付け、SceneMangerにどのゲームロジックがロードされるかを知らせなければなりません。ここで重要なことは、SceneManagerに対しては１つのSubsystemしか紐付けるられないということです。そのため、他のSceneMangerでも利用する単体で動作する共通のSubsystemと特定のシーンに対応するSubsystemを定義する方法が良いプラクティスです。（？）

![](http://i.imgur.com/O0s7Sus.png)

# Creating Scenes

ここでは、MainMenuSceneMangerに紐付けられたMainMenuSystemとLevelSceneManagerに紐付けられたLevelSystemを例に挙げます。基本的にMainMenuには常に同じ内容を表示すると思いますが、LevelSceneは同じLevelSceneManagerを使っていますが設定により内容を変えたくなると思います。To make some scene use the specific SceneManager, the scene must be properly configured.
"Save and Compile"をしてみましょう。

![](http://i.imgur.com/cVezusy.png)

"Save and Compile"を実行したらスクリプトが自動生成されていると思います。MainMenuSceneManagerを右クリックし、Create Scene"を実行すると新しいシーンが生成され_GameManagerと_SceneManagerが自動で追加されていると思います。ここで生成されているManagerはMonoBehaviourですがViewではありません。ここで、このシーンのGameManagerはMainMenuSceneManagerというSceneManagerで動くように設定されています。

また別の方法として、新しいシーンの生成、_GameManagerと_SceneManagerの代わりとなる２つのGameObjectの生成を自分で行うことも可能です。その場合、GameManagerとSceneManagerの各スクリプトをそれぞれGameObjectにドロップしアタッチします。この例ではSceneManagerはLevelSceneManagerになります。

最後に、このシーンのGameManagerにLevelSceneManagerで初期化するように設定します。このシーンをプロジェクト内のフォルダに保存します。

![](http://i.imgur.com/kQWCU2j.png)

このシーンを複製することで同じSceneManagerで動く３つのシーンが出来上がります。

![](http://i.imgur.com/ScBHuqE.png)

# Defining Transitions
ここではいくつかのシーンにトランジションをつけます。MainMenuSystemに入り、MainMenuRootというエレメントを作成しstring型を引数にもつToLevelというコマンドを定義します。

![](http://i.imgur.com/GY0rdAj.png)

LevelSystemの方では、ToMainMenuという引数なしのコマンドを追加します。

![](http://i.imgur.com/nKadJpn.png)

Finally, I'll expand my sub system and register my MainMenuRoot as a globally registered instance. And I do the same for my LevelRoot.

![](http://i.imgur.com/twAVGav.png)

SceneManagerを展開すると、Transitionの追加ボタンがあり、グローバルに定義されたElementのコマンドであればTransitionに紐付けることができます。ToLevelコマンドではLevelSceneaManagerに移動し、ToMainMenuコマンドのではMainMenuSceneManagerに戻るようにします。

![](http://i.imgur.com/NF7xx4w.png)

MainMenuRootがToLevelコマンドを実行すると、LevelSceneManagerの配置されているシーンに繊維します。しかし、levelSceneManagerが配置されているシーンは複数あるため、シーンの遷移先はコード上に定義します。Save and Compileを実行しましょう。

MainMenuSceneManagerをCtrl-Clickすると、IDEが立ち上がりuFrameにより自動で生成されたMainMenuSceneManagerの実装が表示されるはずです。いくつかのコマンドが実装されていますが、基底クラスのメソッドを呼び出す以上のことは何もしていません。ここでは、GetToLevelScenesというメソッドをoverrideしてみます。uFrameDesignerでstring型の引数を指定したため、コード上でもstring型の引数を持っていることが確認できると思います。

I have to return some sort of Enumerable which will have all the scenes I should load additively, in case you provide it with one scene, only that scene will be loaded. In my case I’m going to transition to the scene which corresponds to the name which was passed.

![](http://i.imgur.com/ABxETZ2.png)

ここで、いくつかの追加作業を行う必要があります。MainMenuRootと呼ばれるオブジェクトを作成し、MainMenuRootView([Creating Views](https://github.com/InvertGames/uFrame/wiki/Views) and Views)をドロップします。そしてMainMenuRootをグローバルオブジェクトとして登録します。

![](http://i.imgur.com/eCf83iB.png)

次に、BuildSettingsを表示し作成したシーンを追加します。また、ここでLoadingシーンというuFrameが用意した特殊なシーンも追加します。

![](http://i.imgur.com/dDczT4e.png)

ここで再生ボタンを押すと、MainMenuSceneManagerがSceneManagerとして再生されていることが分かります。MainMenuRootではコマンドが折りたたまれており、パラメーターを渡し実行することが可能です。ここでLevelSceneManagerにLevel2という文字列を入力しシーン名として渡してみます。

![](http://i.imgur.com/GE2ulGB.png)

見てわかるように、Level2というシーンに遷移し、SceneManagerがLevelSceneManagerになっています。次に、MainMenuSceneから他のLevelSceneへの遷移にトランジションをつけます。
しかし、MainMenuに戻る方法がありません。LevelSceneから戻るシーンはMainManuになるはずなのでコードで記述するのはやりすぎです。Level1シーンでLevelRootというオブジェクトを作り、LevelRootViewをドロップします。このオブジェクトも"Use Registered levelRoot Instance"を実行しておきます。

![](http://i.imgur.com/ybek61s.png)

LevelSceneManagerではToMainMenuの遷移を設定します。ここでシーン名を設定できるのでMainMenuSceneを入力します。

![](http://i.imgur.com/1vGDGFq.png)

Playボタンを押します。LevelRootからToMenuを実行するとMainMenuに戻り、また他のLevelに遷移できます。

![](http://i.imgur.com/eGNxAps.png)

# Scene Manager Settings
これで、シーン間をどのように遷移するかが分かりました。次に、シーン間でデータの受け渡しができることを確認しましょう。これを実装する一つの方法はSceneManagerSettingsを使う方法です。Let’s open this up.

![](http://i.imgur.com/kcRpqel.png)

SceneManagerSettingsはpublic sealed partialで定義されているため、継承することはできませんが、プロパティを設定することができます。 Let’s say when loading your scene you want to generate a big world and you want the size of the world to come from the other scene which you transitioned from. ここでは２つのpublicな変数を定義してみます。

![](http://i.imgur.com/n4ULoRR.png)

シーンに戻ってLevelSceneManagerを見てみましょう。LevelSceneManagerの下に追加したプロパティが確認できると思います。これで新しくWidthとHeightを設定することが可能になります。

![](http://i.imgur.com/hOHvOcD.png)

ここで設定した値はデフォルトの値になります。しかしここでは、MainMenuからLevelSceneに遷移する際にMainMenuSceneManagerからこの値を設定し渡せるようにします。
Levelに遷移する際に呼ばれるMainMenuSceneManagerのToLevelTransitionCompleteメソッドをoverrideしコードを記述します。まず、基底クラスのToLevelTransitionCompleteの呼び出しを削除し、LevelSceneManagerを参照し設定を修正します。ここではHeightに100, Widthに400を設定してみます。

![](http://i.imgur.com/1nrWSS4.png)

MainMenuSceneからLevel1に遷移してみると、SceneManagerのWidthが400, Heightが100になっています。

![](http://i.imgur.com/IvdG6eh.png)

このメソッドはシーン遷移のたびに呼ばれるため色々な目的で使うことができます。必ず値をセットする必要はありませんが、既存のSceneManagerを好きなように修正することができます。


# Adjusting Loading Procedure
So now we know how to setup Scene Managers, how to define Transitions, and how to setup Scenes and Settings. Now it’s time to learn a bit about the loading procedure. In every generated Scene Manager code you have plenty of methods which are heavily documented. You can use each entry point to do some stuff which you want, but it’s very important to know what kind of things are accessible from here. First of all you get access to all the defined controllers. You also get access to all the globally registered instances defined in all of the connected subsystems. So in my case I have only LevelRoot, and I can pretty much do everything with it.

![](http://i.imgur.com/xAQd4U8.png)

The loading starts with this OnLoading method which is invoked right before the Load coroutine is started. And this is a coroutine so you can use yield statements here. Like for example, you can use yield return new WaitForSeconds(). Also in this coroutine you have a progress delegate which you can update with some values. For example, I can send a message and some float progress.

![](http://i.imgur.com/sEnPXAY.png)

Right after this coroutine is finished, OnLoaded() is invoked. And when the scene dies, Unload() is invoked. The Setup() method is only invoked when the scene first loads. So now, if we go back to MainMenuScene and try to transition, you can see that we’re loading controllers for 3 seconds, and then we’re in the LevelScene manager.

![](http://i.imgur.com/Z9TWBpN.png)