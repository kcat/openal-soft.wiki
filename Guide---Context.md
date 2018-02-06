## Context Management Functions
### Properties
| Property           | Data Type | Description |
| ------------------ | --------- | ----------- |
| ALC_FREQUENCY      | `i`       | Output frequency |
| ALC_MONO_SOURCES   | `i`       | Requested number of mono sources |
| ALC_STEREO_SOURCES | `i`       | Requested number of stereo sources |
| ALC_REFRESH        | `i`       | Update rate of context processing |
| ALC_SYNC           | `i`       | Flag indicating a synchronous context |

### Functions
* [alcCreateContext](#alccreatecontext)
* [alcMakeContextCurrent](#alcmakecontextcurrent)
* [alcProcessContext](#alcprocesscontext)
* [alcSuspendContext](#alcsuspendcontext)
* [alcDestroyContext](#alcdestroycontext)
* [alcGetCurrentContext](#alcgetcurrentcontext)
* [alcGetContextsDevice](#alcgetcontextsdevice)

#### alcCreateContext
##### Description
This function creates a context using a specified device.

```cpp
ALCcontext* alcCreateContext(
    ALCdevice* device,
    ALCint* attrlist
);
```

##### Parameters
* device - A pointer to a device
* attrlist - A pointer to a set of attributes:
    + `ALC_FREQUENCY`
	+ `ALC_MONO_SOURCES`
	+ `ALC_REFRESH`
	+ `ALC_STEREO_SOURCES`
	+ `ALC_SYNC`

##### Possible Error States
| State              | Description |
| ------------------ | ----------- |
| ALC_INVALID_VALUE  | An additional context can not be created for this device. |
| ALC_INVALID_DEVICE | The specified device is not a valid output device. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
Returns a pointer to the new context (`NULL` on failure).

The attribute list can be `NULL`, or a zero terminated list of integer pairs
composed of valid ALC attribute tokens and requested values.

##### See Also
[alcDestroyContext](#alcdestroycontext),
[alcMakeContextCurrent](#alcmakecontextcurrent)

#### alcMakeContextCurrent
##### Description
This function makes a specified context the current context.

```cpp
ALCboolean alcMakeContextCurrent(
    ALCcontext *context
);
```

##### Parameters
* context - A pointer to the new context

##### Possible Error States
| State               | Description |
| ------------------- | ----------- |
| ALC_INVALID_CONTEXT | The specified context is invalid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
Returns `ALC_TRUE` on success, or `ALC_FALSE` on failure.

##### See Also
[alcCreateContext](#alccreatecontext),
[alcDestroyContext](#alcdestroycontext)

#### alcProcessContext
##### Description
This function tells a context to begin processing.

```cpp
void alcProcessContext(
    ALCcontext *context
);
```

##### Parameters
* context - A pointer to the context

##### Possible Error States
| State               | Description |
| ------------------- | ----------- |
| ALC_INVALID_CONTEXT | The specified context is invalid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
When a context is suspended, changes in OpenAL state will be accepted but will
not be processed.  [alcSuspendContext](#alcsuspendcontext) can be used to
suspend a context, and then all the OpenAL state changes can be applied at once,
followed by a call to [alcProcessContext](#alcProcessContext) to apply all the
state changes immediately.  In some cases, this procedure may be more efficient
than application of properties in a non-suspended state.  In some
implementations, process and suspend calls are each a NOP.

##### See Also
[alcSuspendContext](#alcsuspendcontext)

#### alcSuspendContext
##### Description
This function suspends processing on a specified context.

```cpp
void alcSuspendContext(
    ALCcontext *context
);
```

##### Parameters
* context - A pointer to the context to be suspended

##### Possible Error States
| State               | Description |
| ------------------- | ----------- |
| ALC_INVALID_CONTEXT | The specified context is invalid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
When a context is suspended, changes in OpenAL state will be accepted but will
not be processed.  A typical use of [alcSuspendContext](#alcsuspendcontext)
would be to suspend a context, apply all the OpenAL state changes at once, and
then call [alcProcessContext](#alcprocesscontext) to apply all the state changes
at once.  In some cases, this procedure may be more efficient than application
of properties in a non-suspended state. In some implementations, process and
suspend calls are each a NOP.

##### See Also
[alcProcessContext](#alcprocesscontext)

#### alcDestroyContext
##### Description
This function destroys a context.

```cpp
void alcDestroyContext(
    ALCcontext *context
);
```

##### Parameters
* context - A pointer to the context

##### Possible Error States
| State               | Description |
| ------------------- | ----------- |
| ALC_INVALID_CONTEXT | The specified context is invalid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
A context which is not current can be destroyed at any time (all sources within
that context will also be deleted).
[alcMakeContextCurrent](#alcmakecontextcurrent) should be used to make sure the
context to be destroyed is not current (`NULL` is valid for
[alcMakeContextCurrent](#alcmakecontextcurrent)).

##### See Also
[alcCreateContext](#alccreatecontext),
[alcMakeContextCurrent](#alcmakecontextcurrent)

#### alcGetCurrentContext
##### Description
This function retrieves the current context.

```cpp
ALCcontext* alcGetCurrentContext(ALCvoid);
```

##### Parameters
None

##### Possible Error States
None

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
Returns a pointer to the current context.

##### See Also
[alcGetContextsDevice](#alcgetcontextsdevice)

#### alcGetContextsDevice
##### Description
This function retrieves a context's device pointer.

```cpp
ALCdevice* alcGetContextsDevice(ALCcontext *context);
```

##### Parameters
* context - A pointer to a context

##### Possible Error States
| State               | Description |
| ------------------- | ----------- |
| ALC_INVALID_CONTEXT | The specified context is invalid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
Returns a pointer to the specified context's device.

##### See Also
[alcGetCurrentContext](#alcgetcurrentcontext)

## Context Error Functions
### Error Codes
| Error Code          | Description |
| ------------------- | ----------- |
| ALC_NO_ERROR        | There is not currently an error |
| ALC_INVALID_DEVICE  | A bad device was passed to an OpenAL function |
| ALC_INVALID_CONTEXT | A bad context was passed to an OpenAL function |
| ALC_INVALID_ENUM    | An unknown enum value was passed to an OpenAL function |
| ALC_INVALID_VALUE   | An invalid value was passed to an OpenAL function |
| ALC_OUT_OF_MEMORY   | The requested operation resulted in OpenAL running out of memory |

### Functions
* [alcGetError](#alcgeterror)

#### alcGetError
##### Description
This function retrieves the current context error state.

```cpp
ALCenum alcGetError(ALCdevice *device);
```

##### Parameters
* device - A pointer to the device to retrieve the error state from

##### Possible Error States
None

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
None

## Context Device Functions
### Functions
* [alcOpenDevice](#alcopendevice)
* [alcCloseDevice](#alcclosedevice)

#### alcOpenDevice
##### Description
This function opens a device by name.

```cpp
ALCdevice* alcOpenDevice(
    const ALCchar* devicename
);
```

##### Parameters
* devicename - A null-terminated string describing a device

##### Possible Error States
The return value will be `NULL` if there is an error.

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
Returns a pointer to the opened device.  Will return `NULL` if a device can not be opened.

##### See Also
[alcCloseDevice](#alcclosedevice)

#### alcCloseDevice
##### Description
This function closes an opened device.

```cpp
ALCboolean alcCloseDevice(
    ALCdevice* device
);
```

##### Parameters
* device - A pointer to an opened device

##### Possible Error States
| State              | Description |
| ------------------ | ----------- |
| ALC_INVALID_DEVICE | The specified device name doesn't exist. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
`ALC_TRUE` will be returned on success or `ALC_FALSE` on failure.  Closing a
device will fail if the device contains any contexts or buffers.

##### See Also
[alcOpenDevice](#alcopendevice)

## Context Extension Functions
### Functions
* [alcIsExtensionPresent](#alcisextensionpresent)
* [alcGetProcAddress](#alcgetprocaddress)
* [alcGetEnumValue](#alcgetenumvalue)

#### alcIsExtensionPresent
##### Description
This function queries if a specified context extension is available.

```cpp
ALCboolean alcIsExtensionPresent(
    ALCdevice *device,
    const ALCchar *extName
);
```

##### Parameters
* device - A pointer to the device to be queried for an extension
* extName - A null-terminated string describing the extension

##### Possible Error States
| State             | Description |
| ----------------- | ----------- |
| ALC_INVALID_VALUE | The string pointer is not valid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
Returns `ALC_TRUE` if the extension is available, `ALC_FALSE` if the extension
is not available.

##### See Also
[alcGetProcAddress](#alcgetprocaddress), [alcGetEnumValue](#alcgetenumvalue)

#### alcGetProcAddress
##### Description
This function retrieves the address of a specified context extension function.

```cpp
void* alcGetProcAddress(
    ALCdevice* device,
    const ALCchar* funcName
);
```

##### Parameters
* device - A pointer to the device to be queried for the function
* funcName - a null-terminated string describing the function

##### Possible Error States
| State             | Description |
| ----------------- | ----------- |
| ALC_INVALID_VALUE | The string pointer is not valid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
Returns the address of the function, or `NULL` if it is not found.

##### See Also
[alcIsExtensionPresent](#alcisextensionpresent),
[alcGetEnumValue](#alcgetenumvalue)

#### alcGetEnumValue
##### Description
This function retrieves the enum value for a specified enumeration name.

```cpp
ALCenum alcGetEnumValue(
    ALCdevice* device,
    const ALCchar* enumName
);
```

##### Parameters
* device - A pointer to the device to be queried
* enumName - A null terminated string describing the enum value

##### Possible Error States
| State             | Description |
| ----------------- | ----------- |
| ALC_INVALID_VALUE | The string pointer is not valid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
Returns the enum value described by the enumName string.  This is most often
used for querying an enum value for an ALC extension.

##### See Also
[alcIsExtensionPresent](#alcisextensionpresent),
[alcGetProcAddress](#alcgetprocaddress)

## Context State Functions
### Functions
* [alcGetString](#alcgetstring)
* [alcGetIntegerv](#alcgetintegerv)

#### alcGetString
##### Description
This function returns pointers to strings related to the context.

```cpp
const ALCchar * alcGetString(
    ALCdevice *device,
    ALenum param
);
```

##### Parameters
* device - A pointer to the device to be queried
* param - An attribute to be retrieved:
    + `ALC_DEFAULT_DEVICE_SPECIFIER`
    + `ALC_CAPTURE_DEFAULT_DEVICE_SPECIFIER`
    + `ALC_DEVICE_SPECIFIER`
    + `ALC_CAPTURE_DEVICE_SPECIFIER`
    + `ALC_EXTENSIONS`

##### Possible Error States
| State            | Description |
| ---------------- | ----------- |
| ALC_INVALID_ENUM | The specified parameter is not valid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
`ALC_DEFAULT_DEVICE_SPECIFIER` will return the name of the default output
device.

`ALC_CAPTURE_DEFAULT_DEVICE_SPECIFIER` will return the name of the default
capture device.

`ALC_DEVICE_SPECIFIER` will return the name of the specified output device if a
pointer is supplied, or will return a list of all available devices if a `NULL`
device pointer is supplied.  A list is a pointer to a series of strings
separated by `NULL` characters, with the list terminated by two `NULL`
characters.  See Enumeration Extension for more details.

`ALC_CAPTURE_DEVICE_SPECIFIER` will return the name of the specified capture
device if a pointer is supplied, or will return a list of all available devices
if a `NULL` device pointer is supplied.

`ALC_EXTENSIONS` returns a list of available context extensions, with each
extension separated by a space and the list terminated by a `NULL` character.

#### alcGetIntegerv
##### Description
This function returns integers related to the context.

```cpp
void alcGetIntegerv(
    ALCdevice* device,
    ALCenum param,
    ALCsizei size,
    ALCint* data
);
```

##### Parameters
* device - A pointer to the device to be queried
* param - An attribute to be retrieved:
    + `ALC_MAJOR_VERSION`
    + `ALC_MINOR_VERSION`
    + `ALC_ATTRIBUTES_SIZE`
    + `ALC_ALL_ATTRIBUTES`
* size - The size of the destination buffer provided
* data - A pointer to the data to be returned

##### Possible Error States
| State               | Description |
| ------------------- | ----------- |
| ALC_INVALID_VALUE   | The specified data pointer or size is not valid. |
| ALC_INVALID_ENUM    | The specified parameter is not valid. |
| ALC_INVALID_DEVICE  | The specified device is not valid. |
| ALC_INVALID_CONTEXT | The specified context is not valid. |

##### Version Requirements
OpenAL 1.0 or higher

##### Remarks
The versions returned refer to the specification version that the implementation
meets.

## Context Capture Functions
### Functions
* [alcCaptureOpenDevice](#alccaptureopendevice)
* [alcCaptureCloseDevice](#alccaptureclosedevice)
* [alcCaptureStart](#alccapturestart)
* [alcCaptureStop](#alccapturestop)
* [alcCaptureSamples](#alccapturesamples)

#### alcCaptureOpenDevice
##### Description
This function opens a capture device by name.

```cpp
ALCdevice* alcCaptureOpenDevice(
    const ALCchar* devicename,
    ALCuint frequency,
    ALCenum format,
    ALCsizei buffersize
);
```

##### Parameters
* devicename - A pointer to a device name string
* frequency - The frequency that the data should be captured at
* format - The requested capture buffer format
* buffersize - The size of the capture buffer

##### Possible Error States
| State             | Description |
| ----------------- | ----------- |
| ALC_INVALID_VALUE | One of the parameters has an invalid value. |
| ALC_OUT_OF_MEMORY | The specified device is invalid, or can not capture audio. |

##### Version Requirements
OpenAL 1.1 or higher

##### Remarks
Returns the capture device pointer, or `NULL` on failure.

##### See Also
[alcCaptureCloseDevice](#alcCaptureCloseDevice)

#### alcCaptureCloseDevice
##### Description
This function closes the specified capture device.

```cpp
ALCboolean alcCaptureCloseDevice(
    ALCdevice* device
);
```

##### Parameters
* device - A pointer to a capture device

##### Possible Error States
| State              | Description |
| ------------------ | ----------- |
| ALC_INVALID_DEVICE | The specified device is not a valid capture device. |

##### Version Requirements
OpenAL 1.1 or higher

##### Remarks
Returns `ALC_TRUE` if the close operation was successful, `ALC_FALSE` on
failure.

##### See Also
[alcCaptureOpenDevice](#alccaptureopendevice)

#### alcCaptureStart
##### Description
This function begins a capture operation.

```cpp
void alcCaptureStart(
    ALCdevice *device
);
```

##### Parameters
* device - A pointer to a capture device

##### Possible Error States
| State              | Description |
| ------------------ | ----------- |
| ALC_INVALID_DEVICE | The specified device is not a valid capture device. |

##### Version Requirements
OpenAL 1.1 or higher

##### Remarks
[alcCaptureStart](#alccapturestart) will begin recording to an internal ring
buffer of the size specified when opening the capture device.  The application
can then retrieve the number of samples currently available using the
`ALC_CAPTURE_SAMPLES` token with [alcGetIntegerv](#alcgetintegerv). When the
application determines that enough samples are available for processing, then it
can obtain them with a call to [alcCaptureSamples](#alccapturesamples).

##### See Also
[alcCaptureStop](#alccapturestop), [alcCaptureSamples](#alccapturesamples)

#### alcCaptureStop
##### Description
This function stops a capture operation.

```cpp
void alcCaptureStop(
    ALCdevice *device
);
```

##### Parameters
* device - A pointer to a capture device

##### Possible Error States
| State              | Description |
| ------------------ | ----------- |
| ALC_INVALID_DEVICE | The specified device is not a valid capture device. |

##### Version Requirements
OpenAL 1.1 or higher

##### Remarks
None

##### See Also
[alcCaptureStart](#alccapturestart), [alcCaptureSamples](#alccapturesamples)

#### alcCaptureSamples
##### Description
This function completes a capture operation, and does not block.

```cpp
void alcCaptureSamples(
    ALCdevice* device,
    ALCvoid* buffer,
    ALCsizei samples
);
```

##### Parameters
* device - A pointer to a capture device
* buffer - A pointer to a data buffer, which must be large enough to accommodate
           samples number of samples
* samples - The number of samples to be retrieved

##### Possible Error States
| State              | Description |
| ------------------ | ----------- |
| ALC_INVALID_VALUE  | The specified number of samples is larger than the number of available samples. |
| ALC_INVALID_DEVICE | The specified device is not a valid capture device. |

##### Version Requirements
OpenAL 1.1 or higher

##### Remarks
None

##### See Also
[alcCaptureStart](#alccapturestart), [alcCaptureStop](#alccapturestop)
