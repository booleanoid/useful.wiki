# Git Hub Markdown のリストを集めました。


wow_great_stuff


## URLは自動でリンク付されます。
http://example.com


## 間違えたテキストは
```
\~~Mistaken text.~~
```
~~Mistaken text.~~

## 枠で囲う場合
\`\`\`
function test() {
  console.log("notice the blank line before this function?");
}
\`\`\`

```
function test() {
  console.log("notice the blank line before this function?");
}
```

## シンタックスハイライトする場合
\`\`\`ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
\`\`\`
```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

```php
echo "Hellollo!";
```

## テーブルを利用する場合

First Header  | Second Header
------------- | -------------
Content Cell  | Content Cell
Content Cell  | Content Cell

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

| Name | Description          |
| ------------- | ----------- |
| Help      | Display the help window.|
| Close     | Closes a window     |

| Name | Description          |
| ------------- | ----------- |
| Help      | ~~Display the~~ help window.|
| Close     | _Closes_ a window     |

| Left-Aligned  | Center Aligned  | Right Aligned |
| :------------ |:---------------:| -----:|
| col 3 is      | some wordy text | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |



## リンク
\[\*\*Yahoo\*\*](http://www.yahoo.co.jp/ "Yahoo!リンクのタイトル") 
[**Yahoo**](http://www.yahoo.co.jp/ "Yahoo!リンクのタイトル") 

## 引用/返信
\> 五月雨をあつめて林最上川

> 五月雨をあつめて林最上川

五月雨をあつめて\~\~林\~\~はやし最上川
五月雨をあつめて~~林~~はやし最上川

## 数字リスト
1. ああああ
1. いいいい
1. うううう
1. ええええ

## リスト表示
* リスト１
* リスト２
* リスト３

## 文字を囲う
`これが囲われる`

## チェックボックス
- [ ] 東に行く
- [x] 西に行く


## イタリック
*強調*

_強調_

## ボールド
**強い強調**

## 見出し

# レベル1の見出

レベル1の見出し
===============

レベル2の見出し
---------------

#### レベル4の見出し


## 水平線
* * *
***
*****
- - -