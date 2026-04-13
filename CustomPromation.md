# CustomPromation
Discordなどでルーム宣伝用のテンプレートを作成・コピーできる機能です。
#### テンプレートの定義方法
基本的には、[template機能](https://github.com/tukasa0001/TownOfHost?tab=readme-ov-file#%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88)と同じように設定することが出来ます。<br>
Among Usと同フォルダにある、`./TOHF-DATA/CustomPromation.txt`を編集します。<br>
`タグ:内容`のように記載してください。<br>
改行には\nまたは\<br>を使用します。<br>
また、{変数}のように記載することでその変数の内容が自動的に挿入されます。<br>
| 変数名                                     | 内容           |
|--------------------------------------------|----------------|
| RoomCode<br>Code                           | ルームコード   |
| Map                                        | マップ名       |
| Host<br>HostName                           | ホスト名       |
| ModName                                    | Mod名          |
| AbbreviationModName<br>ForkId              | Mod名の略称    |
| ModColor                                   | Modの色        |
| ModVersion<br>PluginVersion<br>Version     | Modバージョン  |
| Roles                                      | 有効な役職一覧 |
| Server                                     | サーバー名     |
| BuildType                                  | ビルド構成     |

記載例:
```
p1:{Code}\n{Map}\n{Host}\n{ForkId}\n{Server}\n誰でも
p2:{Code}\n{ForkId}\n{Server}\n{Map}\n誰でも
p3:{Code}\nTOH-F\n誰でも
```
## テンプレートの使用方法
ゲーム内チャットにて、`/cmd gp [タグ]`を入力し、送信します。<br>
コマンドを送信すると、指定したタグに対応するテンプレートがクリップボードにコピーされます。
