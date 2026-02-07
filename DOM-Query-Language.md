## HTML

* Node: https://pkg.go.dev/golang.org/x/net/html#Node
* NodeSet: `type NodeSet iter.Seq[*Node]`
* ValueSet: `type ValueSet iter.Seq[Value]`
* ChildNodes: `.* as NodeSet`
* ChildNodes: `.name as NodeSet`
* Descendants: `.** as NodeSet`
* NodeSelect: `@cond as NodeSet`
* NodeAttr: `.$attr as NodeSet`

```go
echo doc.**.users@($name == "ken").$age.0
```

