## Code style/basic mistakes

* Thou shalt `@include` the mixins and `@extend` the selectors as the first rules in the body of a selector. Example:
```sass
.foo {
    // @extend
    // @include
    
    // rules
}
```
* Thou shalt leave a blank line between selectors. Example:
```sass
.foo {
    // rules
}

.bar {
    // rules
}
```