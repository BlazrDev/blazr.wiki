# How to render something:

Batch rendering is used. To begin a batch you should call the 
```cpp
RenderAPI::BeginBatch()
```
function. Then you can add quads to the batch using 
```cpp
RenderAPI::DrawRectangle()
```
function. At the end of the batch, use 
```cpp
RenderAPI::EndBatch()
```
to send data to the GPU followed by 
```cpp
RenderAPI::Flush()
```
to render the data.