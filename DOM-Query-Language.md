## DQL

* HTML Node: https://pkg.go.dev/golang.org/x/net/html#Node
* HTML NodeSet: `type NodeSet iter.Seq[*Node]`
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

## NodeSelect: expr@cond

It is equivalent to

```go
NodeSet_Cast(func(yield func(NodeType) bool) {
    it := expr.XGo_Enum()
    it(func(self NodeSet) bool {
        if cond {
            yield(self.XGo_Node())
        }
    })
})
```

