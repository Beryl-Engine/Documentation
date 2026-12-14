# Compute Shaders
Compute Shaders are a type of <xref:Beryl.Rendering.Resources.Shader> that executes arbitrary logic rather than logic that drives rendering. They're a convenient way to run code on the GPU, allowing highly parallel and highly performant logic operations.

## Writing Compute Shaders
Compute Shaders use the same [authoring workflow](authoring.md) as regular shaders, but whilst defining a `compute` function stage.

```slang
[Shader("compute")]
[NumThreads(x, y, z)]
void Compute(uint3 id: SV_DispatchThreadID)
{
    // Do compute work here!
}
```

## Executing Compute Shaders
Any Shader with a `compute` function stage can queue it's execution via <xref:Beryl.Rendering.Resources.Shader.EnqueueDispatch(System.UInt32,System.UInt32,System.UInt32)>. This does not immediately execute the Shader but rather this queues the shader to be executed at an optimal time in the render pipeline.

## Compute IO
It's common to need to pass data from the CPU to a compute shader, or retrieve data written by a compute shader. This can be done through the [RWStructuredBuffer](https://docs.shader-slang.org/en/latest/external/core-module-reference/types/rwstructuredbuffer-012c/) Slang type.

```slang
RWStructuredBuffer<float> MyBuffer;

[Shader("compute")]
[NumThreads(64, 1, 1)]
void Compute(uint3 id: SV_DispatchThreadID)
{
    MyBuffer[id.x] *= 2;
}
```

### Reading
The results of a `RWStructuredBuffer` can be read through the <xref:Beryl.Rendering.Resources.Shader.ReadBuffer``1(System.String)> method. This returns a <xref:Beryl.Rendering.Resources.BufferReadback`1>.

```csharp
Shader? myCompute = Application.ResourceProvider.GetResource<Shader>("MyCompute.slang");
if (myCompute != null)
{
	myCompute.EnqueueDispatch(10, 1, 1);

	BufferReadback<float> readback = myCompute.ReadBuffer<float>("Results");
	readback.Completed += () => BerylConsole.Log(readback.Data[0].ToString());
}
```

### Writing
The initial values of a `RWStructuredBuffer` can be written to through the <xref:Beryl.Rendering.Resources.Shader.SetBuffer``1(System.String,System.ReadOnlySpan{``0})> method.

```csharp
Shader? myCompute = Application.ResourceProvider.GetResource<Shader>("MyCompute.slang");
if (myCompute != null)
{
	Span<float> buffer = stackalloc float[8];
	buffer[0] = 10;
    buffer[1] = 20;

	myCompute.SetBuffer("Initial", buffer);
}
```