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
| META_TAG_NOT_FOUND | The searched meta tag is not found |
| BAD_VALUE | A conversion went wrong because value synthax an expected type are not compatible |

### Methods

#### Constructor

Make a new instance of a WebProcess (i. e. load a new web engine) and enable any communication between the program and the web engine.

#### Destructor

Destroy the current WebProcess. This function needs to unload the web engine if it is dynamically loaded or loaded from another executable.

#### `String getSource()`

Return the current page source code. If no web page is loaded, this function returns an empty string.

#### `List<(String, String)> getMetaTag()`

Return page's meta tags with the order (name, value) used for cutomize the browser.

#### `bool loadPage(String url)`

Load a page from a given URL. If the request succeeds, it returns true (the event pageLoadState will be sent when the page loading state change).

#### `{String,int,float,bool} metaValue(String name)`

Return the current value given by the meta tag named `name`. The return type of the function is given by it last in the compile time therefore the programmer have to chose the type of the tag in his source code. String type supports all types of values. The others does not support all values. As a consequence, if a value is not compatible with the
expected type or the meta tag is not found, it return the *zero* value ("" for string, 0 for int or float or false for bool) and push an error.

#### `WebProcessErrorCode pullError()`

It returns the current error code emitted by another method.

#### `bool refresh()`

Refresh the page. If the page is successfully refreshed, the function returns true. If an error occurs or the page is not loaded, this function returns false. See `Error codes` section for more information.

#### `WID winId()`

Return the current window id. This id has the same type of name between operating system.

The return value's type is called WID and it is an alias type name for:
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

## The `PagePolicy` object

This object contains a list of key-value couple that must be given to the `WebEngine` object

### Policies

#### Boolean policy

This following list contains all of the policy attributes that have to be specified with a boolean. This list is packaged in the source code under an enumerator named PagePolicyBoolean

| Name | Description |
| ---- | :---------- |
|| // TODO: Implements the table |

#### Level policy

This following list contains all of the policy attributes that have to be specified with a value gradient. This list is packaged in the source code under an enumerator named PagePolicyBoolean

| Name | Description | Values |
| ---- | :---------- | ------ |
|| // TODO: Implements the table ||

### Methods

#### `addBooleanPolicy(PagePolicyBoolean policy, bool value)`

#### `bool booleanPolicy(PagePolicyBoolean policy)`

#### `addLevelPolicy(PagePolicyValue policy, uint level)`

#### `uint levelPolicy(PagePolicyValue policy)`