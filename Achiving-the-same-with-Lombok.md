A lot of people asked me about achieving the same using Lombok. Despite this is not the core of this library, I came across [a really good discussion thread about it](https://github.com/projectlombok/lombok/issues/2197) on lombok's repository. I encourage everyone to read it to fully understand why such functionality is not already provided.

A quick way to achieve masking with Lombok requires a little bit of coding yourselves, on your projects, helpfully you can still use my library using the `MaskUtils` as follow.

Let's suppose we have the following class with a sensible attribute:
```java
    @AllArgsConstructor
    @Getter
    @ToString
    public class MaskedUsingLombok {
        private final String unsensibleString;
        private final String sensibleString;
    }
```
The `toString` will return something like the following:
```code
LombokTest.MaskedUsingLombok(unsensibleString=..., sensibleString=...)
```
So, it's not good, the first step would be to *exclude* `sensibleString` from the `toString` formation, as following:
```java
    @AllArgsConstructor
    @Getter
    @ToString
    public class MaskedUsingLombok {
        private final String unsensibleString;
        @ToString.Exclude
        private final String sensibleString;
    }
```
But with only this approach, `sensibleString` attribute will not be printed out:
```code
LombokTest.MaskedUsingLombok(unsensibleString=...)
```
So, now we need to print something else on its behave. That's when the annotation `@ToString.Include` comes in handy:
```java
    @AllArgsConstructor
    @Getter
    @ToString
    public class MaskedUsingLombok {
        private final String unsensibleString;
        @ToString.Exclude
        private final String sensibleString;

        @ToString.Include
        public String maskedSensibleString() {
            return MaskUtils.mask(this.sensibleString, 2,2,'*');
        }
    }
```
Now again, we test our code and see the following output:
```code
LombokTest.MaskedUsingLombok(unsensibleString=...,maskedSensibleString=...)
```
How can make the attribute name be the same as the attribute? That's when the annotation attribute `name` is helpful:

```java
    @AllArgsConstructor
    @Getter
    @ToString
    public class MaskedUsingLombok {
        private final String unsensibleString;
        @ToString.Exclude
        private final String sensibleString;

        @ToString.Include(name="sensibleString")
        public String maskedSensibleString() {
            return MaskUtils.mask(this.sensibleString, 2,2,'*');
        }
    }
```

And finally, we have what we wanted:
```code
LombokTest.MaskedUsingLombok(unsensibleString=...,sensibleString=...)
```

I hope this helps!