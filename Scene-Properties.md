#Scene Properties

[Watch on Youtube](https://www.youtube.com/watch?v=shlvL6Fhq8o)

Sometimes when designing your logic, you want to rely on values that come from a view, like position, rotation, or distance to something. Scene properties act almost like regular properties, except that its value is set in the view.

![](http://i.imgur.com/CwP86Nb.png)

For example, you have two elements, one containing a property of the other type that you want to reference. This is created by simply creating a property and then dragging the connector from the property to your target element. Both elements have their views defined. Additionally, your main element view has a "~Changed" binding to the property that you are using to reference your secondary element. In your scene, you could use a few objects prepared utilizing the main view, along with a single object that has the secondary view you are referencing.

![](http://i.imgur.com/HtbAkFI.png)

例えば、Triangleを常にSquareの方向に向かせたいとすれば、SquareのpositionをどうにかしてTriangleに送る必要があります。これは明らかにViewに属する情報です。そのため、初めにSquareにScene Propertyを定義する必要があります。Scene Propertyを定義するには、まずSquareのViewModelにAvatarPositionというVector型の通常プロパティを定義します。そして、そのプロパティの出力をドラッグしてViewにつなげます。


Save and Compileを実行し、SquareのControllerを開きます。squareのプロパティにAvatarPositionが追加され、Scene Propertyの値が利用可能であることが分かります。

![](http://i.imgur.com/4nBynfY.png)

次に、SquareのViewを開きます。CalculateAvatarPositionという特別なメソッドが作られている事がわかると思います。（Calculate{SceneProperty}Nameという規則で生成される）
これをoverrideし、uFrameにどのようにこの値を計算するのかを伝えます。この例ではStartメソッドでキャッシュした_transformを使って、_transform.positionを返します。内部では、このメソッドはUpdate毎に呼び出され、uFrameがこのプロパティの追跡しViewModelのプロパティの値を更新するようになっています。

![](http://i.imgur.com/LedtH9D.png)

TriangleエレメントのViewを見ると、バインディングを追加したとき既にTargetChangedハンドラーが定義されていることが分かります。このメソッドの中で、基底クラスの呼び出しを削除し、プロパティとのバインディングを追加しましょう。

    this.BindProperty(MainElementName.Target.AvatarPositionProperty, p =>
        transform.up = (p - transform.position).normalized;
        )).DisposeWhenChanged(Triangle.TargetProperty);

![](http://i.imgur.com/JJW2DPJ.png)

***NOTE*** このハンドラーにあるpはAvatarPositionと同じVector3型です。DisposeWhenChangedメソッドはTargetの値が変わった時にバインディグを外すためのメソッドです。transform.up = (p - transform.position).normalizedはTriangleはスプライトをpの位置に向かせるため処理です。

これはViewの参照を持たずにViewのプロパティにアクセスするための良い例です。ここにはTargetのViewを見つけるという処理は書かれていません。代わりにTargetのViewModelを参照しています。さらに、Controllerの処理にScene Propertyを使用したり、Scene PropertyからComputed Propertyを作るといった使い方も可能です。

## Tweaking Scene Property

AvatarPositionの値を最新に保つようにCalculateAvatarPositionメソッドはUpdate毎に呼ばれるため、パフォーマンスが懸念されるかもしれません。この処理は、好きなように効率的で柔軟な方法に変更することができます。SquareエレメントのViewに、GetAvatarPositionObservableというメソッドがあります。（Get{SceneProperty}Observableという規則で生成される）このメソッドをoverrideすると、AvatarPositionを更新するためのObservable型の値を定義することができます。

![](http://i.imgur.com/60UMpKl.png)

    protected override IObservable<Vector3>GetAvatarPositionObservable()
    {
        return PositionAsObservable;
    }


ここで何かしらの値を返せば、CalculateAvatarPositionは必ずしも使われません。ReactiveExtensionsとObservable型に詳しければ、ここで自由にObservable型の値を返すことができます。もしUniRxに詳しくなければ、uFrameはPositionAsObservableといったObservable型のHelperプロパティを提供しています。PositionAsObservableは、Viewに存在するObservable型のオブジェクトで、Vector3を引数にもつハンドラーによって購読（Subscribe）することができます。このObservable型の値を返すことで、uFrameはフレーム毎にCalculateAvatarPositionを呼び出す代わりにPositionAsObservableを購読（Subscribe）し、AvatarPositionの値を更新します。

このようにObservable型を使う良い点は、Viewのpositionの値が変化したときのみハンドラーが処理されるところです。これはScene Propertyを更新する上で本当に効率的です。

![](http://i.imgur.com/6N1vYSk.png)

また、この方法は非常に柔軟です。Observable型であれば、便利なチェインメソッドを使うことで簡単に別のObservableを作ることができます。例えば、positionの変化を１秒に１度だけ検知し更新するようにしたい時に、拡張メソッドのSampleを使うことで簡単に実装できます。この方法ではプロパティは値の変化時に１秒に１度だけ更新されます。

![](http://i.imgur.com/rNXDowY.png)

    protected override IObservable<Vector3>GetAvatarPositionObservable()
    {
         return PositionAsObservable.Sample(TimeSpan.FromSeconds(1f));
    }


Observable型を返すことでCalculateAvatarPositionメソッドは使われなくなります。このメソッドを使うようにするには、このObservableで受け取る値に対しSelectでCalculateAvatarPositionを通して値を返すようにします。In this case, you're not going to use whatever comes from your position obersvable. Instead, you'll want to return your CalculateAvatarPosition, but this will only be invoked once your actual position has changed. So basically, you can divide it into when to do it and actually what to do, so here you can provide any kinds of calculations given that you actually use this method.

![](http://i.imgur.com/1KcOnOW.png)

    protected override IObservable<Vector3>GetAvatarPositionObservable()
    {
        return PositionAsObservable.Sample(TimeSpan.FromSeconds(1f)).Select(p=>CalculateAvatarPosition());
    }