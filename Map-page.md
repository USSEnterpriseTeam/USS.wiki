# Map

Le map est un squelette permettant d'appliquer une fonction à chaque cases d'un tableau.
Le code permettant de l'utiliser est le suivant.

```OCaml
let tab = Vector.create Vector.float32 100;;
for i = 0 to Vector.length a - 1 do
      Spoc.Mem.set a i i 
done;;

let res = map (kern a -> a +. 1.f) tab;; 
```
Le tableau _res_ va ainsi contenir le même résultat que le tableau _tab + 1_.