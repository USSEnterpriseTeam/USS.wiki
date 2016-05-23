# Map
[[Home|Home]]

Le map est un squelette permettant d'appliquer une fonction à chaque cases d'un tableau.
Le code permettant de l'utiliser est le suivant.

```OCaml
let tab = Vector.create Vector.float32 10;;
for i = 0 to Vector.length tab - 1 do
      Spoc.Mem.set a i (float_of_int i);
      Printf.printf "%f, " (Spoc.Mem.get a i)
done;;
Printf.printf "\n";;

let res = map (kern a -> a +. 1.) tab;; 

for i = 0 to Vector.length res - 1 do
      Printf.printf "%f, " (Spoc.Mem.get res i)
done;;
Printf.printf "\n";;
```
Output
```
0.000, 1.000, 2.000, 3.000, 4.000, 5.000, 6.000, 7.000, 8.000, 9.000,
1.000, 2.000, 3.000, 4.000, 5.000, 6.000, 7.000, 8.000, 9.000, 10.000
```

Une fonction map2 permet d'appliquer un map sur deux tableaux.

```OCaml
let tab1 = Vector.create Vector.float32 10;;
let tab2 = Vector.create Vector.float32 10;;
for i = 0 to Vector.length tab1 - 1 do
     Spoc.Mem.set tab1 i (float_of_int i);
     Spoc.Mem.set tab2 i (float_of_int (Spoc.Mem.length tab2 - i))
done;;

let res = map2 (kern a b -> a +. b) tab1 tab2;;
```