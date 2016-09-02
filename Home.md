# PyInstaller Compability

Pyinstaller cannot find package from python's SetupTool's `entry_point`s. [Please check](https://github.com/pyinstaller/pyinstaller/issues/305) You see this error when you run your `freeze`d application:`sqlalchemy.exc.NoSuchModuleError: Can't load plugin: sqlalchemy.dialects:cockroachdb`

Solution is to register manually in your project code:

```py
from sqlalchemy.dialects import registry
registry.register("cockroachdb", "cockroachdb.sqlalchemy.dialect", "CockroachDBDialect")
```
