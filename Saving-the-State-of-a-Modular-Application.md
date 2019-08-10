In [First Steps](https://github.com/dowerner/QtModularUiPack/wiki/First-Steps) we described how to create a simple ad-hoc application based on the on-board capabilities of the ModularApplication-widget. While it is great that this application can be fully customized we also want to be able to save the state of the application so once we close it and open it again it stays as it was. Luckily, ModularApplication-widget has us covered in this regard, offering a save system based on the popular json-file format.
To save the state of the application just use the following parameter during initialization.
```python
from QtModularUiPack.Widgets import ModularApplication
ModularApplication.standalone_application(title='MyApp', 
                                          window_size=(640, 480), 
                                          configuration_path='app_config.json')
```
The parameter "configuration_path" can be used to save the configuration to any path. Given the file exists, the next time the application is launched it will restore its configuration.