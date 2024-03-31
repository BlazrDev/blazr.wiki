# Introduction to logging in Blazr

For logging we use the **Log** class which is located in the **Blazr** namespace.
There are two loggers:
> - Core logger (BLZR_CORE)
> - Client logger (BLZR_CLIENT)

To use these loggers, you can use predefined macros:
### - Core Logger:
```cpp
BLZR_CORE_INFO(message)
```
```cpp
BLZR_CORE_WARN(message)
```
```cpp
BLZR_CORE_ERROR(message)
```
```cpp
BLZR_CORE_FATAL(message)
```
```cpp
BLZR_CORE_CRITICAL(message)
```

### - Client Logger:
```cpp
BLZR_CLIENT_INFO(message)
```
```cpp
BLZR_CLIENT_WARN(message)
```
```cpp
BLZR_CLIENT_ERROR(message)
```
```cpp
BLZR_CLIENT_FATAL(message)
```
```cpp
BLZR_CLIENT_CRITICAL(message)
```

### Example:
```cpp
BLZR_CORE_WARN("This is a warning!");
```
