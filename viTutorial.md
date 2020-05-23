## vi コマンドを有効にしよう

ViVi は優しい vi エディターなので、vi コマンドを有効にしない限り、普通のテキストエディタとして使用できます。
また、vi は難しいというイメージを持ってしまい、食わず嫌いになっている人も少なくないと思います。
<br>しかし、vi コマンドを覚えると少ないキーストロークで編集を行うことが可能になり、編集速度があがり、
手放せなくなる人も少なくありません。

というわけで、まずは vi コマンドを有効にしましょう。

メニューの Settings > viCommand がチェックされていない場合は、それを選んでチェックしましょう。
それで無事 vi コマンドが使えるようになります。

<img src="https://github.com/vivisuke/openViVi/blob/master/screen/SettingsViCommand.png" width=600 />

## vi モード

vi コマンドが有効な場合、挿入モードで Esc キーを押すと、vi コマンドモードに遷移します。
<br>vi コマンドモードではテキストカーソル形状がアイビームから文字下半分矩形に変わり、
右下のモード表示が「ins」から「vi」に変わります。

<img src="https://github.com/vivisuke/openViVi/blob/master/screen/viMode.png" width=600 />

挿入モードでは押下したキーが文書に挿入されますが、vi コマンドモードでは押下したキーは vi コマンドとして解釈されます。

vi コマンドモードから挿入モードに切り替えたい場合は i キーを押すか、右下のモードドロップダウンで「ins」を選びます。

<img src="https://github.com/vivisuke/openViVi/blob/master/screen/toInsMode.png" width=600 />
