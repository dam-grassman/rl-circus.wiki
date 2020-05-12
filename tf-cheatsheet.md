### PlaceHolder

```tf.placeholder(dtype=tf.float32, shape=(None, None), name="")```
- Allocated storage for data (such as for image pixel data during a feed)
- Initial values are not required (but can be set, see tf.placeholder_with_default)

### Variable

```tf.Variable()```


- For parameters to learn
- Values can be derived from training
- Initial values are required (often random)
