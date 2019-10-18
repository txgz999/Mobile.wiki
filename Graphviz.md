### Some tricks using graphgiz

1) Put node in the position I want:
```    
    pos="1,2!"
```
it works only when using the neato engine

2) Show node as class (label takes multiple lines) 
```
    node[shape=record];
```

2a) we can give each row in the label a id, so we can add edge not just connecting two nodes, but connects two rows in these two nodes
```
    n1 [ label="{aaa|<fb>bbb}" ]
    n1:fb->n2:fc;
```

3) how to keep items in a row to be displayed in the same order as we set in rank
instead of using
```
    {rank=same; a;b;c; }
```
use
```
    {rank=same; a->b->c [style=invis]; }
```

