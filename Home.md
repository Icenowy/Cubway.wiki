# Cubway Wiki

## Manifest

Unlike other WebApp containers, there is no concept of manifest file in cubway. The HTML file itself is the manifest. We use HTML metadata to provide the initial information of the WebApp.

- <code>win_title</code> is the title of the window
- <code>win_size</code> is the size of the window (format: 320x240)
- <code>win_fullscreen</code> determines whether the window shows fullscreen
- <code>win_position</code> determines whether the window shows in the center of the screen (specify value "center" to put it in the center of the screen)
- <code>win_flag</code> is either "below" or "above"
- <code>win_scrollbar</code> determines the scroll bar status (see [Test/scrollbar](https://github.com/Icenowy/Cubway/tree/master/Test/scrollbar) for detail)
- <code>win_frameless</code> makes the window frameless if set
- <code>win_transparent</code> makes the background of the window to be transparent if set
- <code>init_script</code> is the JavaScript script to be evaluated when the page is loaded

All of above are optional. There is an example:

```html
<meta name="win_title" content="Test" >
<meta name="win_size" content="640x480" >
<meta name="win_position" content="center" >
<meta name="init_script" content="init()" >
```

## JavaScript

Cubway is implemented using the [QtWebKit Bridge](http://qt-project.org/doc/qt-4.8/qtwebkit-bridge.html) which provides an approach to inject QObjects into JavaScript context in the browser as global variables. The following global objects are automatically added:

- GUI
- Modules
 
### GUI

The GUI object provides a number of methods to operate the window:

    void winTitle(String title)
    void winResize(Number w, Number h)
    void winCenter()
    void winPos(Number x, Number y)
    void winFullScreen()
    void winMaximize()
    void winMinimize()
    void winNormal()
    Object winSizeHint()
    Object scrollBarInfo()

And there are also some miscellaneous methods:

    void msgbox(String title, String content)
    String fileDialog(String dir, String filters)
    
Many properties of [QWebView](http://doc.qt.io/qt-5/qwebview.html) are available, including properties inherited from [QWidget](http://doc.qt.io/qt-5/qwidget.html).

### Modules

The <code>Modules</code> object has a method <code>load</code>, which can load and return a builtin or external module (C++ extension).

    Object load(String module_name)

#### Builtins

##### FileSystem

    Boolean exists(String file)
    String read(String file)
    Array<String> list(String dir)

Example:
```javascript
var fs = Modules.load('FileSystem');
console.log(fs.read('/proc/uptime'));
console.log(fs.list('/sys'));
```
Output:
```
17178.79 26105.10
["block", "bus", "class", "dev", "devices", "firmware", "fs", "hypervisor", "kernel", "module", "power"]
```
    
##### Process

    Array<String> argv
    String platform
    String getEnv(String name)
    Object exec(String cmd, Array<String> args)
    bool execDetached(String cmd, Array<String> args)
    void quit()

Example:
```javascript
var process = Modules.load('Process');
console.log(process.getEnv('LANG'));
```
Output:
```
zh_TW.UTF-8
```

#### External

The plugin (aka module) system is powerful. It is easy to build a C++ extension and load it in JavaScript dynamically. Here is a simple example, which provides pixmaps of icons specified by the system theme.

Firstly, create the module directory:
```
mkdir Modules/IconLoader
cd Modules/IconLoader/
```
Create code files:

`IconLoader.pro`
```
TEMPLATE = lib
QT += gui
TARGET = IconLoader
DEPENDPATH += .
INCLUDEPATH += .

HEADERS += IconLoader.h
SOURCES += IconLoader.cpp
```
`IconLoader.h`
```cpp
#ifndef _MODULES_ICONLOADER_H
#define _MODULES_ICONLOADER_H


#include <QtCore>
#include <QObject>
#include <QIcon>


class IconLoader: public QObject
{
    Q_OBJECT
    Q_PLUGIN_METADATA(IID "org.subway.Cubway.IconLoader")
    public:
    Q_INVOKABLE QPixmap getIconFromTheme(QString name, int width, int height);
};


#endif //_MODULES_ICONLOADER_H
```
`IconLoader.cpp`
```cpp
#include "IconLoader.h"


QPixmap IconLoader::getIconFromTheme(QString name, int width, int height){
  return QIcon::fromTheme(name).pixmap(width, height);
}
```
Compile it:
```
qmake
make
```
Load and use it in JavaScript:
```javascript
var IconLoader = Modules.load('IconLoader');
var icon = IconLoader.getIconFromTheme('document-new', 16, 16);
var image = document.createElement('img');
icon.assignToHTMLImageElement(image);
document.body.appendChild(image);
```
You will see a `document-new` icon show on the page.

Some a bit more complicated modules are available in the `Modules` directory.