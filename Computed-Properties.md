#Computed Properties

[Watch on Youtube](https://www.youtube.com/watch?v=09gPdNbidDs)

Computed Propertyは独立したプロパティを使って定義/表現されるプロパティです。通常のプロパティの出力をComputed Propertyにドラッグして繋げることで通常プロパティへの依存を表現できます。例えば、ElementプロパティのFirstNameとLastNameプロパティに依存するFullNameというComputed Propertyをもつことが可能です。

![](http://i.imgur.com/smUOT6q.png)

コードを生成すると、ViewModelのメソッドをoverrideすることが可能になります。overrideメソッドはCompute{PropertyName}という命名規則で作られます。この例ではComputeFullNameになります。

![](http://i.imgur.com/eocw4Pg.png)

基底クラスのメソッドの実行部分を削除し、自分でFullNameを返す処理を記述するメソッドを作ることができます。

![](http://i.imgur.com/i45BGku.png)

対応するViewはリアルタイムにComputed Propertyを使うことができます。依存するプロパティが更新されるたびに、Computed Propertiesに通知されViewModelで定義されているメソッドを通して再計算されます。

![](http://i.imgur.com/NcgF9Lu.png)

![](http://i.imgur.com/D0aYCtA.png)

**ADVANCED TECHNIQUE**

uFrameでは子Elementのプロパティにも依存させることができます。ここでは、子ElementのEmployeeCardViewModelを使います。

![](http://i.imgur.com/Pd7UUwm.png)

親エレメントの子エレメントへの参照になっているプロパティからコネクターをドラッグし、Computed Propertyにつなぎます。コネクターをつなげると"+"ボタンが追加されます。これをクリックするとCardエレメントからComputed Propertyが依存するプロパティを選択することができます。
この例では、親エレメントのCardプロパティが子エレメントにつながっています。Computed PropertyのCardエレメントのIDプロパティを選択します。

![](http://i.imgur.com/1aZkbRj.png)

子エレメントを使うようにComputed Propertyの計算メソッドを修正します。FullNameはどうように持ちますが、CardがあればCardのIDを追加します。

![](http://i.imgur.com/Mdo5oga.png)

インスペクタ上でViewModelの参照の追加を忘れないでください。ここでCardのViewModelへの参照を追加します。

![](http://i.imgur.com/RlsBTTa.png)

When we hit play, we can see that the employee ID "3" is added to the name. Change this number and you'll see that it updates in real time.

![](http://i.imgur.com/6e0U6Jg.png)

![](http://i.imgur.com/TO1pX2Z.png)

If you really need to do some crazy things like multiple level dependency, you can still do it using the code itself. For example, on your ViewModel, once you've defined a computed property, you'll get two methods. One of these is "GetComputedPropertyNameDependents" ("Get~Dependents"). Here it's "GetFullNameDependents" because our computed property is named "FullName". Our base invocation which returns all the dependencies expressed in the diagram, but you can also add your own here. And of course, you're responsible for keeping track of those.

![](http://i.imgur.com/kgxCXOF.png)

You'll also always get a bind method on the ViewModel, where you can setup any events and observables and invoke the "ResetComputedPropertyName()" (Reset~()), reassigning all the dependents for that computed property and recalculating it. So for example, if you didn't have the ability to setup that dependency in your diagram, you could set it up by resetting your dependency every time that property is changed. In this case, even if you change the card, it's going to work automatically for you.

![](http://i.imgur.com/XAWaZQg.png)

Computed Propertyは通常のプロパティ、シーンプロパティに依存することも可能ですが、Computed Propertyの出力を別のComputed Propertyにつなげることも可能です。

![](http://i.imgur.com/ZYgz8qV.png)

Computed PropertyはState Machineのトリガーにすることもできます。これについてはStateMachineのチュートリアルで説明します。