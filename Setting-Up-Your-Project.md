# Downloading and Installing
You can use either the official release on the asset store, [or download the most up-to-date version here](https://github.com/InvertGames/uFrame) and replace the uFrameComplete/uFrame folder that's in your current project.

#Initial Setup
Window -> uFrame Designerから新しいuFrameのプロジェクトを作成することができます。プロジェクト名を入力し"Create Project"をクリックすると新しいプロジェクト＆ダイアグラムが作成されます。一つのプロジェクトで複数のダイアグラムを作成することが可能です。ダイアグラムではすべてのエレメントを自由に配置しレイアウトすることができます。

プロジェクトのHierarchyの下に、作成したプロジェクト名のフォルダが作成されていることが確認できるはずです。uFrameで作成した全てのプロジェクトファイル、ダイアグラムファイル、生成されたスクリプトはこのフォルダ下に保存されます。始める前にダイアグラムを覚えやすい名前に変更することをお勧めします。

#Game Managers and Scene Managers
各シーンは**GameManager**と**SceneManager**を含みます。GameManagerは全てのuFrameのクラスの中で最も長くゲームに配置されます。GameMangerはUnityのDontDestoryOnLoadを使う事でシーンをまたいで存在し続けます。GameMangerの主な役割は各シーンでScneManagerを初期化＆初期設定をすることです。

SceneManagerは各シーンの処理を行い、GameManagerにより管理・アクセスされます。SceneMangerは同時に２つ以上存在するべきではありません。SceneManagerの主な役割は、コンテナーの初期化とゲームを実行するために必要なオブジェクトを適切にロードすることです。この役割の中には、ViewModelのコンテナーへの登録、Viewの生成・初期化、Controllerの生成・初期化が含まれます（？）。

#Preparing the Scene
uFrameDesigner上で右クリックし、SceneMangerを生成し、"MainMenuSceneManger"や"LevelSceneManager"といったようにシーンに対応する名前をつけましょう。
同じ画面上で"AudioSystem", "AISystem", "MovementSystem"といった[Subsystem](https://github.com/InvertGames/uFrame/wiki/Subsystems)を作成することでSceneManagerはそれらのSubsystemの初期化処理を行います。SceneMangerは１つのSubsystemとしか紐付けられませんが、Subsystemからさらに別のSubsystemを紐付けることで機能を追加していくことができます。

![](http://i.imgur.com/PLOPUU8.png)

Subsystemを生成するとクリックしドラッグすることでSceneManagerと紐付けることができます。
すべての紐付けが完了したら"Save and Compile"ボタンを押します。

![](http://i.imgur.com/O0s7Sus.png) ![](http://i.imgur.com/AQmbno1.png)

"Save and Compile"を実行すると、uFrameのフォルダにいくつかのクラスが生成されていることが確認できます。Designerファイルは、uFrameによって管理されるため、直接修正することはありません。しかし、編集するスクリプトは別のフォルダ下に保存されています。生成されたLevelSceneManagerがそれにあたります。

![](http://i.imgur.com/LVKGeIo.png)

LevelSceneManagerで動くシーンの準備します。準備に伴い_GameMangerと_SceneManagerという名前の２つのGameObjectが生成されています。GameMangerコンポーネントを_GameMangerに、LevelSceneManagerコンポーネントを_SceneManagerオブジェクトに追加してください。最後に、GameManagerにこのSceneManagerで動作させることを伝えるためインスペクター上でSceneManagerを配置します。シーンを保存しuFrameを使う準備が完了します。

![](http://i.imgur.com/c7veAuR.png)
![](http://i.imgur.com/MJMr1x4.png)
![](http://i.imgur.com/MG47sZL.png)