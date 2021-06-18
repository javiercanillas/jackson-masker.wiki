#MaskString annotation
This annotation tells the Jackson `ObjectMapper` how to deal when serialization of the method result or field. 

The argument this annotation support are:
- `maskCharacter`: this attribute defines which is the masking character to be used when masking your data. The default value is `*`, so if your text is something like `hello world` and you mask it, it will be like `***********`. Other options I have seen being used are `#`, `$`or even ˜@˜.
- `keepLastCharacters`: this attribute defines how many characters from the last part of the string you are willing to left unmasked. By default the value is 0 (highest level masking). But sometimes is enough to mask part of the string. For example, in case this attribute has a value of 2, then the string `hello world` will be changed to `*********ld`. _If the original string content size is equal or less than the value of this attribute, then no masking is done._

Examples:

```java
    public static class TestObject {

        private String stringValue;
        @MaskString
        private String sensitiveString;
        @MaskString(keepLastCharacters = 6)
        private String sensitiveStringKeepLastCharacters;
        @MaskString(keepInitialCharacters = 1)
        private String sensitiveStringKeepInitialCharacters;
        @MaskString(keepLastCharacters = 6, maskCharacter = '#')
        private String sensitiveStringKeepLastCharactersWithCustomMask;
        @MaskString(keepInitialCharacters = 1, keepLastCharacters = 6, maskCharacter = '#')
        private String sensitiveStringKeepInitialKeepLastCharactersWithCustomMask;
    }
```

- `stringValue` content will not be masked at all.
- `sensitiveString` will be masked using default char `*`, leaving not initial or final characters unmasked.
- `sensitiveStringKeepInitialCharacters` will be masked using default char `*`, but leaving the first 6 characters unmasked.
- `sensitiveStringKeepLastCharactersWithCustomMask` will be masked using char `#`, but leaving last 6 characters unmasked.
- `sensitiveStringKeepInitialKeepLastCharactersWithCustomMask` will masked using char `#`, but leaving first character and last 6 characters unmasked.

