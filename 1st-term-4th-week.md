# 今回のテーマ

今回のテーマは以下になります。

- 制御構文1 - 条件分岐
- 配列
- 制御構文2 - 繰り返し処理

今回覚えなければならない用語は以下です。

- 制御構文
- 条件分岐 (if 文、if 命令)・条件式・条件演算子
- 繰り返し処理（for 文/命令, foreach 文/命令）・ループ・ループ継続条件式
- 配列・要素・添字（添え字、インデックス）
- 変数のスコープ

# 教材をセットアップする
以下の手順で学習用の教材を準備します。

1. プロジェクトがない人は、新しいプロジェクトを作る（半角英数で名づける）
   - 2D/3D ではとりえあず 2D を選んでください
   - 3D を選んだ場合も、特に問題はありません
   - 2D/3D は後で切り替えることができます
2. [4th_week_exercise.unitypackage](https://github.com/dsuz/unity-programming-exercise-1st-term-2020/raw/master/UnityPackages/4th_week_exercise.unitypackage) をダウンロードし、作ったプロジェクトにインポートする
3. これ以降は授業内で解説・説明します。

最初の目標は InOutController に書かれている内容を理解することです。

# 制御構文・条件式・条件演算子

## 実行してみる

教材のインポートが完了したら、シーン "InputAndOutput" を開き、以下の手順で動作を確認せよ。

1. シーン内の Condition オブジェクトが無効になっていること、InOut, Variable オブジェクトが無効になっていることを確認する
   - 無効になっているオブジェクトにアタッチされているスクリプトは実行されません
2. Condition オブジェクトが有効になっていること
3. Condition オブジェクトにアタッチされている Condition Controller スクリプト コンポーネントが有効になっていること
4. シーン "InputAndOutput" を実行する
5. Console に結果が出力される
6. Visual Studio で Condition Controller スクリプトを開く
7. コードのどのあたりで Console の出力のどれが出力されたのか推測する

## 解説

1. if 文は制御構文の一つ（他にもある）
2. if 文を使うと、条件分岐をさせることができる
3. if 文は条件式を指定し、条件式が真 (true) である時にブロック（直後の {} で囲まれた部分）が実行される
   - 条件式が偽 (false) である場合はそのブロックは実行されず、次の条件判定を行うか、それらがなければ次のコードが実行される
4. 条件判定には大まかに分けて if と switch がある。以下のキーワードを使う。
   1. if
      - else if
      - else
   2. switch
      - case
      - break
      - default

条件分岐について、まずは if (else if, else) を覚えましょう。switch を使うと効率的に書ける場合もあるが、なくても if だけで書くことはできます。他の人の書いたコードに switch が出てきた時に、それを見て「switch の書き方」を調べたり、「どういう時に switch を使うとよいか」を考え、最終的に両方使えるようになればよいです。

## 課題

ConditionController の 40, 41 行目にコメントとして課題が書かれている。これに回答せよ。

# 入力の受け取り方

シーン "InputAndOutput" の Input オブジェクトにアタッチされている KeyboardInput Controller, MouseInputController にキーボード・マウスの入力検出処理が書いてあるので、それを参考にすること。

Update() 内で以下の関数・プロパティを使うことで「入力」を検出することができる。最初はキーボードの入力を検出する GetKey 系を使い、マウスを使いたい時はマウス入力系を使う。しかし慣れたらすぐに Input Manager 系を学んで使った方がよい。

- GetKey 系（キーボードの入力を検出する）
  - Input.GetKey() - キーが押されていたら true, そうでない時は false を返す
  - Input.GetKeyDown() - キーが離されている状態から押された時に true を返す
  - Input.GetKeyUp() - キーが押されている状態から離された時に true を返す
- マウス入力系（マウスのクリックを検出したり、マウスの位置を取得する）
  - Input.GetMouseButton() - マウスのボタンが押されていたら true, そうでない時は false を返す
  - Input.GetMouseButtonDown() - マウスのボタンが離されている状態から押された時に true を返す
  - Input.GetMouseButtonUp() - マウスのボタンが押されている状態から離された時に true を返す
  - Input.mousePosition
- Input Manager 系（Input Manager を経由した、キーボード・マウス・ジョイスティック共通の入力を検出する
  - Input.GetAxis() - 入力方向を指定して入力値を取得する
  - Input.GetAxisRaw() - 入力方向を指定して入力値を取得する
  - Input.GetButton() - ボタンが押されていたら true, そうでない時は false を返す
  - Input.GetButtonDown() - ボタンが離されている状態から押された時に true を返す
  - Input.GetButtonUp() - キーが押されている状態から離された時に true を返す
- Touch 系（スマホなどタッチスクリーンのタッチ入力を検出する）
  - Input.touches
  - Input.GetTouch()

Touch 系は必要になるまではとりあえず扱わない。Input Manager 系はすぐに扱うので、キーボード・マウス入力の検出に慣れておくこと。

# 変数のスコープとアクセス修飾子

シーン "InputAndOutput" の Input オブジェクトにアタッチされている ScopeController にスコープとアクセス修飾子の使用例が書いてあるので、それを参考にすること。

以下の言葉を覚えておくこと。

- メンバ変数（フィールド）
- ローカル変数
- スコープ（変数のスコープつまり変数の有効範囲）

また、以下のパターンを覚えておくこと。

![](https://user-images.githubusercontent.com/4126881/86537427-fa2c6800-bf29-11ea-80c4-94dd1c71d143.png)

アクセス修飾子はメンバ変数宣言（と関数の定義）の前に public もしくは private とつける。public の場合は外部からのアクセスが可能になる。現時点での外部からのアクセスとしては、Inspector からの読み書きができるようになる。private の場合は外部からのアクセスはできない。なお、アクセス修飾子を省略した場合は private になる。

# 参考資料

今回の内容は、以下の資料では下記の部分に相当する。

- 条件分岐 (if)
  - Unity の教科書 - Chapter2: 2-5-1 ~ 2-5-3
  - 独習 C# - 第4章: 4.1
  - [paizaラーニング C# 入門編](https://paiza.jp/works/cs/primer) - #2
- メンバ変数（フィールド）
  - Unity の教科書 - Chapter2: 2-8-1
  - 独習 C# - 第7章: 7.2
  - [paizaラーニング C# 入門編](https://paiza.jp/works/cs/primer) - #9 - 09
- 変数のスコープ
  - Unity の教科書 - Chapter2: 2-5-4
  - 独習 C# - 第7章: 7.3.8
  - [paizaラーニング C# 入門編](https://paiza.jp/works/cs/primer) - #6
- アクセス修飾子
  - Unity の教科書 - Chapter2: 2-8-4
  - 独習 C# - 7.1, 8.1
  - [paizaラーニング C# 入門編](https://paiza.jp/works/cs/primer) - #7