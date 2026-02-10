## HTML

* Node: https://pkg.go.dev/golang.org/x/net/html#Node
* NodeSet: `type NodeSet iter.Seq[*Node]`
* ValueSet: `type ValueSet iter.Seq[Value]`
* ChildNodes: `.name as NodeSet`
  * `.ident`
  * `."element-name"`
* ChildNodes: `.* as NodeSet`
* Descendants: `.** as NodeSet`
* NodeSelect: `@cond as NodeSet`
  * `@(condExpr)`     // expression should return bool
  * `@callExpr(args)` // expression should return bool
  * `@ident`          // ident is an element name
  * `@"element-name"` // element name
* NodeAttr: `.$attr as NodeSet`
  * `.$attr`
  * `.$"attr-name"`

```go
echo doc.**.users@($name == "ken").$age.0
```

