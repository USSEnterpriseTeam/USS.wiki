#Generate
[[Home|Home]]

Le _Generate_ permet d'initialiser un tableau grâce à une fonction.
Cette fonction doit prendre en paramètre l'index de la case à traiter.

```OCaml
let res = generate (kern i -> i *. 10.) 10;;
for i = 0 to Vector.length res - 1 do
     Printf.printf "%f, " (Spoc.Mem.get res i)
done;;
Printf.printf "\n";;
```
Output 
```
0.000, 10.000, 20.000, 30.000, 40.000, 50.000, 60.000, 70.000, 80.000, 90.000,
```