libfwsi comes with Python-bindings named pyfwsi.

Below are examples how use pyfwsi.
They assume you have a working version of pyfwsi on your system.
To build pyfwsi see [Building](Building).

# Import

To be able to use pyfwsi in your Python scripts add the following import:

```
import pyfwsi
```

# Get version

The get_version() module function can be used to retrieve the version of the pyfwsi.

```
pyfwsi.get_version()
```

This will return a textual string (Unicode) that contains the libfwsi version.
Since pyfwsi is a wrapper around libfwsi it does not have a separate version.

# Also see

```
import pyfwsi

help(pyfwsi)
help(pyfwsi.None)
```

