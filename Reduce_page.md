#Reduce
[[Home|Home]]


Le _Reduce_ permet de contracter un tableau en une seule case à partir d'une fonction s'appliquant sur deux cases.

Exemple:

```OCaml
let a = Vector.create Vector.float32 500000;;

for i = 0 to Vector.length a - 1 do 
  Spoc.Mem.set a i 1.;
done;;

let c = reduce (kern a b -> (a +. b)) a;;
Printf.printf "res = %f\n" c;
```

Output
```
500000.000
```