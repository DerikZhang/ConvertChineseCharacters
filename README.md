# ConvertChineseCharacters

Plugin for Sublime text 3 for convert chinese characters, allowing you to convert your .js, .json, and .css files.

If you use Sublime Text 2, you can see <a href="https://github.com/thunkli/ConvertChineseCharactersFor2">ConvertChineseCharactersFor2</a>

<img width="1026" alt="image" src="https://github.com/DerikZhang/ConvertChineseCharacters/assets/9244137/2ddb6c73-9500-4f61-bad3-324ae48556f7">

Before:
```
{\"type\":\"text\",\"id\":1136950638266298368,\"content\":\"\",\"attachments\":[]}
```

After:
```
{"type":"text","id":1136950638266298368,"content":"","attachments":[]}
```

## Features

* Add default file prefix as json
* Chinese Characters To Unicode
* Unicode to Chinese Characters

## Install

* Clone the source code into your sublime text's package folder, such as "~/Library/Application\ Support/Sublime\ Text/Packages/"

* Setup key bindding command like
```json
[
    {
        "keys": ["super+shift+u"],
        "command": "chinese_characters_to_unicode"
    },
    {
        "keys": ["super+shift+i"],
        "command": "unicode_to_chinese_characters"
    },
    {
        "keys": ["super+shift+j"],
        "command": "unicode_to_chinese_and_json_decode"
    }
]
```


## Usage

Select one or more characters and run "convertChineseCharacters" form the context menu. Each character will be replaced.

# License

MIT
