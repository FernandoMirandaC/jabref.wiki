Classe encontrada em src/main/java/org.jabref.util.strings

| D | Condição | Situação para True | Situação para False |
|---|---|---|---|
| 26 | isDelimiter(this.content.charAt(index)) | caractere correspondente a posição index deve estar contigo na string delimiter | caractere correspondente ao index não pode estar contigo na string delimiter |
| 26 | index < contentLength | index < tamanho da string content(contentLength) | index >= tamanho da string content(contentLength) |
| 40 | c = quoteChar | caractere(c\) = caractere de quote(quoteChar) | caractere(c\) != caractere de quote(quoteChar) |
| 43 | index < contentLength | index < tamanho da string content(contentLength) | index >= tamanho da string content(contentLength) |
| 47 |isDelimiter(c\) | o caractere(c\) deve estar contido na string delimiters | o caractere(c\) não está contido na string delimiters |
| 63 | hasMoreTokens | index < tamanho da string content | index >= tamanho da string content |


| Test Case | Entrada | Saida esperada |
|:---:|---|---|
| simpleToken | content = "Token"<br>delimiters = ""<br>quoteChar = 'n' | hasMoreTokens = **true**<br>nextToken = "Token" |
| edgeDelimiter | content = "Token to test"<br>delimiters = " "<br>quoteChar = 'n'  | nextToken = "Token to" |
| noDelimiter | content = "Token"<br>delimiters = " "<br>quoteChar = 'a' | nextToken = "Token" |
| onlyDelimiters | content = "Token"<br>delimiters = "Token"<br>quotechar = 'a' | hasMoreTokens = **false** |

**OBS** : A decisão da linha 26 (isDelimiter(this.content.charAt(index)) && index < contentLength) encontrada <a href="https://github.com/JabRef/jabref/blob/main/src/main/java/org/jabref/logic/util/strings/QuotedStringTokenizer.java"> AQUI </a> foi alterada, já que em casos onde a string fornecida de **content** se encontra vazia, ou em casos onde a string **delimiters** contém todos os caracteres presentes em **content** a condição retorna a exceção ***StringIndexOutOfBoundsException***, o que não acredito que seja o resultado desejado. Trocando a ordem das condições de (isDelimiter(this.content.charAt(index)) && index < contentLength) para (index < contentLength  && isDelimiter(this.content.charAt(index))) fará com que o método construtor não tente mais acessar uma área inexistente da string content.