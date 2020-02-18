## Simple Custom Node

Define you own custom node is easy. All you need is create new class and extend **UniNode** base class

```csharp
[CreateNodeMenu("Examples/SimpleCustomNodes/SimpleDemoNode",nodeName = "Simple Node")]
public class SimpleDemoNode: UniNode
{

}

```

After that your node would be look like

![](https://i.gyazo.com/404bb28ffbd2ec251a57c899ebe6ca56.png)

Hm...No so pretty as you imagine, i think. But now we can add several additional parameters to our node.

## Define inspector

```csharp
[CreateNodeMenu("Examples/SimpleCustomNodes/SimpleDemoNode",nodeName = "Simple Node")]
public class SimpleDemoNode: UniNode
{
    [SerializeField]
    private int intDataOne;
    
    public int intDataTwo;
    
}

```

![](https://i.gyazo.com/2304e2ea273680aeac0c84d3eb411a83.png)

But there is still no way to data connection. Let's fix that!

## Define Node Ports

```csharp
[CreateNodeMenu("Examples/SimpleCustomNodes/SimpleNode",nodeName = "Simple Node")]
public class SimpleDemoNode : UniNode
{

    [SerializeField]
    private int intDataOne;
    
    public int intDataTwo;

    [PortValue(PortIO.Input)]
    public int inInt;

    [PortValue(PortIO.Output)] 
    public float outInt;

}

```
![](https://i.gyazo.com/6b1abf830ebea523a2fc3a8a20ffc7df.png)