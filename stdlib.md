# Introduction #
The Prismscript standard library is home to functions commonly needed by script-writers across domains. Nothing in this library is allowed to directly interact with the host's system, meaning that it is safe to include in any executing context. On the other hand, this also means that it usually isn't enough to build a practical script, so complementary libraries will need to be loaded.

This library is not guaranteed to be available to all scripts, since its inclusion is subject to the whims of the application's author.

# Provides #
## Subnamespaces ##
  * [lang](stdlib_lang.md)
  * [math](stdlib_math.md)