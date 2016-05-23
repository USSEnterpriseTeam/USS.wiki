# Sort
[[Home|Home]]

La fonction _Sort_ permet de trier un tableau. Elle ne permet de trier que des tableaux en puissance de 2.

La fonction prise en entrée est la fonction de test sur deux cases du tableau

Exemple:
```OCaml
let a = Vector.create Vector.float32 (16);;

for i = 0 to Vector.length a - 1 do
  let r = Random.float 1000. in
  Spoc.Mem.set a i (r)
done;;

sort(kern a b -> if (a >. b) then 1. else 0.) a;;

for i = 0 to Vector.length a - 1 do
     Printf.printf "%f " (Spoc.Mem.get a i)
done;;
Printf.printf "\n";;
```
Output
```
987.177307 926.038879 866.1592 786.668030 756.637573 652.787109 625.315002 597.822937 559.742188 341.638580 311.009979 248.343262 167.445480 153.847855 90.988983 9.766215
```
