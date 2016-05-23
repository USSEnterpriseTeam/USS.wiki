#Stencil
[[Home|Home]]

Le squelette de _Stencil_ applique un stencil une dimension sur un tableau. Le stencil en question est un rayon à passer en entrée de la fonction. Les cases de début de tableau seront traités avec les cases de fin de tableau et réciproquement.

Exemple:

```OCaml
let a = Vector.create Vector.float32 7;;
for i = 0 to Vector.length a - 1 do
  Spoc.Mem.set a i ((float_of_int i) +. 1.)
done;;

let b = stencil (kern a b -> a +. b) a 2;;
for i = 0 to Vector.length b - 1 do
  Printf.printf "%f " (Spoc.Mem.get b i)
done;;
Printf.printf "\n";;
```

Output 
```
19.000 17.000 15.000 20.000 25.000 23.000 21.000
```
