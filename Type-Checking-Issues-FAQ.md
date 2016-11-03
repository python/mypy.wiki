### Most Common Issues

See [Mypy documentation](http://mypy.readthedocs.io/en/latest/common_issues.html) for some common issues
you are likely to encounter when annotating code.

### Signature of "method" incompatible with supertype "BaseClass"

Mypy checks that method overrides have signatures compatible with base classes, as incompatible signatures
can result in runtime errors. However, sometimes legacy code uses incompatible overrides, or sometimes
mypy doesn't understand that the override is actually safe.

**Workaround:** Update signature to be compatible, or add `# type: ignore` after the method header (on the same line mentioned in the 
error message).