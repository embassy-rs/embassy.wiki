Not everything needs to be unsafe. The PAC is not unsafe, and certain functions that can cause memory corruption if used improperly are not unsafe. embassy assumes that code is not malicious and the developer is somewhat competent.

What is unsafe:
- `clone_unchecked()`
- `steal()`

What is not unsafe:
- reading/writing to flash

See https://github.com/embassy-rs/embassy/issues/4226

TODO: add more examples.