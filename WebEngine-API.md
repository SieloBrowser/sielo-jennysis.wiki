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

