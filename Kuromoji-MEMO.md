```java
package io.github.yuokada;

import com.atilika.kuromoji.ipadic.Token;
import com.atilika.kuromoji.ipadic.Tokenizer;
import com.atilika.kuromoji.ipadic.Tokenizer.Builder;

import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.util.List;

public class Demo
{

    public static void main(String[] args)
    {
        // https://qiita.com/masato_ka/items/2bae7f1e8ce245443947
        String input = "井口裕香ちゃんと一風堂のラーメンが食べたい";
        String userDict = "# 単語,　形態素解析結果の単語, 読み, 品詞\n" +
                "井口裕香,井口裕香,イグチユカ,名詞\n" +
                "一風堂,一風堂,イップウドウ,名詞\n" +
                "一蘭,一蘭,イチラン,名詞\n" +
                "元祖長浜,元祖長浜,ガンソナガハマ,名詞\n";
        InputStream inputStream = new ByteArrayInputStream(userDict.getBytes());
        Builder builder = new Tokenizer.Builder();
        Tokenizer tokenizer = null;
        try {
            tokenizer = builder.mode(Tokenizer.Mode.NORMAL)
                    .userDictionary(inputStream)
                    .build();
        }
        catch (IOException e1) {

        }
        List<Token> tokens = tokenizer.tokenize(input);
        tokens
                .stream()
                .map(e -> e.getSurface() + " " + e.getAllFeatures())
                .forEach(System.out::println);
        tokens
                .stream()
                .map(e -> e.getAllFeaturesArray()[0])
                .forEach(System.out::println);
    }
}

```

----
```
# Output
井口裕香 名詞,*,*,*,*,*,*,イグチユカ,*
ちゃんと 副詞,一般,*,*,*,*,ちゃんと,チャント,チャント
一風堂 名詞,*,*,*,*,*,*,イップウドウ,*
の 助詞,連体化,*,*,*,*,の,ノ,ノ
ラーメン 名詞,一般,*,*,*,*,ラーメン,ラーメン,ラーメン
が 助詞,格助詞,一般,*,*,*,が,ガ,ガ
食べ 動詞,自立,*,*,一段,連用形,食べる,タベ,タベ
たい 助動詞,*,*,*,特殊・タイ,基本形,たい,タイ,タイ
名詞
副詞
名詞
助詞
名詞
助詞
動詞
助動詞
```