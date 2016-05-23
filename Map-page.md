# Map

Le map est un squelette permettant d'appliquer une fonction à chaque cases d'un tableau.
Le code permettant de l'utiliser est le suivant.

```OCaml
let tab = Vector.create Vector.float32 10;;
for i = 0 to Vector.length tab - 1 do
      Spoc.Mem.set a i i 
done;;

let res = map (kern a -> a +. 1.f) tab;; 
for i = 0 to Vector.length tab - 1 do
      Printf.printf "%f, " (Spoc.Mem.get a i)
done;;
Printf.printf "\n";
for i = 0 to Vector.length res - 1 do
      Printf.printf "%f, " (Spoc.Mem.get res i)
done;;
Printf.printf "\n";
```
Le tableau _res_ va ainsi contenir le même résultat que le tableau _tab + 1_.

Une fonction map2 permet d'appliquer un map sur deux tableaux.

```OCaml
let tab1 = Vector.create Vector.float32 10;;
let tab2 = Vector.create Vector.float32 10;;
for i = 0 to Vector.length tab1 - 1 do
     Spoc.Mem.set tab1 i i;
     Spoc.Mem.set tab2 i (Spoc.Mem.length tab2 - i)
done;;

let res = map2 (kern a b -> a +. b) tab1 tab2;;
```