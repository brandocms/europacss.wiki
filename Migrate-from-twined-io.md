### MEDIA

**IO**:
```scss
@include media('>=md') {
  article {
    // ...
  }
}
```

**EUROPA**:
```postcss
@responsive >=md {
  article {
    /* ... */
  }
}
```

### SPACE

**IO**:
```scss
article {
  @include space(margin-top, xl);
}

article {
  @include media(xs) {
    @include space(margin-top, md);
    @include space(margin-bottom, md);
  }
}
```

**EUROPA**:
```postcss
article {
  @space margin-top xl;
}

article {
  @space margin-y md xs;
}
```

### OFFSET

**IO**:
```scss
article {
  @include offset(-1);
}
```

**EUROPA**:
```postcss
article {
  @column-offset -1;
}
```

### PAD

**IO**:
```scss
article {
  @include pad(left, 2);
}

article {
  @include media(xs) {
    @include pad(left, 2);
  }
}
```

**EUROPA**:
```postcss
article {
  @space padding-left 2;
}

article {
  @space padding-left 2 xs;
}
```

### PUSH

**IO**:
```scss
article {
  @include push(left, 2);
}
```

**EUROPA**:
```postcss
article {
  @space margin-left 2;
}
```

### PULL

**IO**:
```scss
article {
  @include pull(left, 2);
}
```

**EUROPA**:
```postcss
article {
  @space margin-left -2;
}
```