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