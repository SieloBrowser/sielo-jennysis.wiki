# Abstract

Sielo Browser is designed to run some web engine. As a consequence, an
architecture built around one web engine is unbelievable. As a consequence, it
is required to create an API designed to link a Web engine such as Webkit and
Sielo.

For versatility purposes, this API needs to work without any graphical user
interface API other than native libraries such as Win32 API for Windows or
Xorg/Wayland API for Linux. As a consequence, only the Widget identifier is shared
by this API without any other graphical content.

# Objects and functions

This API is split between three main objects packaged under one namespace
named `WebEngine`. These objects are defined as follows:

## The `WebProcess` object

This object manages all process used by this web engine. It is able to create and kill any process and view processor and memory use for each of these.

### Error codes

If errors occur when the object is in use, it last will emit an error that can be available when calls `pullError` function. Errors codes are an enumerator entry and the type is named WebProcessErrorCode.

| Name | Description |
| ---- | :---------- |
| NO_ERROR | No error occurs from the beginning of this object life or the error was already pulled. |
| NOT_IMPLEMENTED_ERROR | The current web engine does not have the called feature available |
| NO_PAGE_ERROR | The current web engine does not currently have loaded web page |

### Methods

#### Constructor

Make a new instance of a WebProcess (i. e. load a new web engine) and enable any communication between the program and the web engine.

#### Destructor

Destroy the current WebProcess. This function needs to unload the web engine if it is dynamically loaded or loaded from another executable.

#### `WID winId()`

Return the current window id. This id has the same type of name between operating system.

The return value's type is called WID and it is an alias type name for:
 * HWND under Microsoft Windows platform
 * long under Xorg/Wayland platform
 * int under Apple MacOS

#### `bool loadPage(String url)`

Load a page from a given URL. If the request succeeds, it returns true (the event pageLoadState will be sent when the page loading state change).

#### `String getSource()`

Return the current page source code. If no web page is loaded, this function returns an empty string.

#### `bool refresh()`

Refresh the page. If the page is successfully refreshed, the function returns true. If an error occurs or the page is not loaded, this function returns false. See `Error codes` section for more information.

### Events

## The `WebView` object

This object defines any possible interaction between the web view and Sielo.

### Parameters

### Methods

### Events

## The `DevTools` object

This object defines the interface between the developer tools server in the web engine and the developer tools client provided by Sielo.

### Parameters

### Methods

### Events

