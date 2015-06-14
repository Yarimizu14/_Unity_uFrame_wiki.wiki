# Introduction
データとゲーム上のデータ表示部分を分離することはuFrameのMVVMパターンの[コアコンセプト](https://github.com/InvertGames/uFrame/wiki/Core-Concepts)の一つです。この概念の重要な部分はViewはゲーム内に、ViewModelとControllerはデータ領域に存在するためお互いのことを知らないということです。

![](http://i.imgur.com/0MShghM.png)

# Scene First Collections
See [Instantiation Scenarios and Methods](https://ghe.ca-tools.org/yarimizu-kensei/_uFrame_wiki/wiki/Instantiation-Scenarios-and-Methods)

# Creating Your ViewModel
Collectionを扱う上で通常最初に考えるこことは、ViewModelを作成しCollectionに追加するということでしょう。この処理は通常、Controllerで行なわれます。例えば、EnemiesというCollectionとCreateEnemyというコマンドを持つEnemyManagerについて考えてみましょう。

![](http://i.imgur.com/oyYtP7A.png)

CollectionにEnemyを追加したい時にはCreateEnemyを呼びだすことにし、EnemyManagerContolllerのCreateEnemyコマンドをoverrideしましょう。:

    public override void CreateEnemy (EnemyManagerViewModel enemyManager)
    {
        base.CreateEnemy (enemyManager);

        var enemy = new EnemyViewModel(EnemyController); //create the ViewModel using the corresponding Controller
        enemyManager.Enemies.Add(enemy); //add the ViewModel to our collection
    }

# Instantiating Your View
次に、ViewModelに対するViewがアタッチされたGameObjectをインスタンス化することで、ゲームの表示を更新します。 In your EnemyManagerView you can add a special binding called CreateEnemyView where you'll instantiate your EnemyView.

![](http://i.imgur.com/TUp0ShV.png)

    /// This binding will add or remove views based on an element/viewmodel collection.
    public override ViewBase CreateEnemyView(EnemyViewModel item) {

        // here you can specify a prefab to use, a ViewModel to associate with, and a starting position
        // the prefab must be located in a Resources folder and have an EnemyView attached
        var v = InstantiateView(item);
        return v;
    }

ここでプレハブは以下の条件を満たさなければなりません。

* エレメントに対応する名前をもつ。（この例ではEnemy）
* Resourcdesフォルダーの中に入っている。uFrameはエレメントに対応する名前のプレハブをResourcesフォルダーから探し出します。
* {ElementName}Viewの命名規則でつけられたViewがアタッチされている（。この例ではEnemyView）

または、プレハブを使うプレハブを指定することも可能です。

    /// This binding will add or remove views based on an element/viewmodel collection.
    public override ViewBase CreateEnemyView(EnemyViewModel item) {

        // here you can specify a prefab to use, a ViewModel to associate with, and a starting position
        // the prefab must be located in a Resources folder and have an EnemyView attached
        var v = InstantiateView("PrefabName", item);
        return v;
    }

or...

    /// This binding will add or remove views based on an element/viewmodel collection.
    public override ViewBase CreateEnemyView(EnemyViewModel item) {

        // here you can specify a prefab to use, a ViewModel to associate with, and a starting position
        // the prefab must be located in a Resources folder and have an EnemyView attached
        var prefab = (GameObject)Resources.Load("SomeFolderWithinResources/SomeOtherFolderIfNeeded/PlayerViewPrefab");
        var v = InstantiateView(prefab, item);
        return v;
    }

このように指定する場合でも以下の条件は満たさなければなりません。

* {ElementName}Viewの命名規則でつけられたViewがアタッチされている（。この例ではEnemyView）

EnemyManagerViewでは、生成時の親となるGameObjectを指定することも可能です。

![](http://i.imgur.com/KWVUZWJ.png)

# Additional Resources
* [Instantiation Scenarios and Methods](https://github.com/InvertGames/uFrame/wiki/Instantiation-Scenarios-and-Methods)
* [Aahz's RTS Example Project](https://github.com/InvertGames/uFrame/wiki/Examples)