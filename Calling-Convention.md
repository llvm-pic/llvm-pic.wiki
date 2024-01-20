Use special function registers 0x70 - 0x7F as preferred registers because we don't need to switch bank to access (cheaper)

- do we need recursion?
- can we do recursion?
- do we need to save stack frames?
- does tail call recursion work (with xc8)?

Can't call same multiple function multiple times because memory for e. g. local variables is allocated statically (at compile time). If multiple instances of the same function would be called recoursively, local variables of the previous function would be overritten. 