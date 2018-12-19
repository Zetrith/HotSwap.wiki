![](https://i.imgur.com/r1Y4Saa.png)

The mod adds a _Hot Swap_ button to the ingame dev mode. After clicking it, all mod assemblies are searched for types with an attribute [HotSwappable] from which methods are updated at runtime. The attribute is searched by name, so you can just create your own one and not have to add any dependencies.

Here's the code for the attribute:
```
[AttributeUsage(AttributeTargets.Class)]
public class HotSwappableAttribute : Attribute
{
}
```