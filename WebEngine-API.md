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

### Parameters

### Methods

#### Constructor

Make a new instance of a WebProcess (i. e. load a new web engine) and enable any communication between the program and the web engine.

#### Destructor

Destroy the current WebProcess. This function needs to unload the web engine if it is dynamically loaded or loaded from another executable.

#### winId

Return the current window id. This id has the same type of name between operating system.

The return value's type is called winId and it is a alias type name for:
 * HWND under Microsoft Windows platform
 * long under Xorg/Wayland platform
 * int under Apple MacOS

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

