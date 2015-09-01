# Cubway WIKI

## How it works

### Manifest

Unlike other WebApp containers, there is no concept of manifest file in cubway. The HTML file itself is the manifest. We use HTML metadata to provide the initial information of the WebApp.

- <code>win_title</code> is the title of the window
- <code>win_size</code> is the size of the window (format: 320x240)
- <code>win_position</code> determines whether the window shows in the center of the screen (specify value "center" to put it in the center of the screen)
- <code>win_flag</code> is either "below" or "above"
- <code>win_scrollbar</code> determines the scroll bar status (see [Test/scrollbar](https://github.com/Icenowy/Cubway/tree/master/Test/scrollbar) for detail)
- <code>init_script</code> is the JavaScript script to be evaluated when the page is loaded.

All of above are optional. See [Test](https://github.com/Icenowy/Cubway/tree/master/Test) for detail.

### JavaScript

Cubway is implemented using the [QtWebKit Bridge](http://qt-project.org/doc/qt-4.8/qtwebkit-bridge.html) which provides an approach to inject QObjects into JavaScript context in the browser as global variables. The following global objects are automatically added:

- GUI
- Modules
 
#### GUI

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

#### Modules

The <code>Modules</code> object has a method <code>load</code>, which can load and return a builtin or external module (C++ extension).

    Object load(String module_name)

##### Builtins

###### FileSystem

    Boolean exists(String file)
    String read(String file)
    Array<String> list(String dir)
    
###### Process

    Array<String> argv
    String Platform
    String getEnv(String name)

##### External

See [Modules](https://github.com/Icenowy/Cubway/tree/master/Modules) for detail.