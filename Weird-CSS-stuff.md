Flexbox
  - Safari stretches an image that has object-fit: cover inside a flex that should stretch to match.
```
img {
  object-fit: cover;
  align-self: flex-start;
  height: 100%;
}
```