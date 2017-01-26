## Code style/basic mistakes

* Thou shalt leave a blank line between selectors. Example:
```sass
.foo {
    // rules
}

.bar {
    // rules
}
```

* Use `>` instead of `& >`.

```sass
.foo {
  > .bar {
    // rules
  }
}
```

* Use `::` instead of `:` to style pseudo-elements ([MDN](https://developer.mozilla.org/en/docs/Web/CSS/Pseudo-elements)):

```sass
.foo::before {
    // rules
}
```