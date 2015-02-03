# Git Hub Markdown のリストを集めました。


##


wow_great_stuff

## URLは自動でリンク付されます。
http://example.com

## 間違えたテキストは
\~~Mistaken text.~~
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