🔧 Cheatsheet express
 
Déc → Bin : divisions /2 + restes (bas→haut).
Bin → Déc : somme des puissances de 2 où il y a des 1.
Bin ↔ Hex : grouper/dégrouper par 4 bits.
Déc → Hex : divisions /16 + restes (0..F).

|========================================================|

1) 101101₂ = 1·2⁵ + 0·2⁴ + 1·2³ + 1·2² + 0·2¹ + 1·2⁰ = 45₁₀

2) 
Hex → Bin : remplacer chaque hex par 4 bits.
Ex. 0x2F = 0010 1111₂
Bin → Hex : grouper par 4 bits (à droite), convertir chaque groupe.
Ex. 1101 0110₂ = 0xD6

3) 
Déc → Hex : divisions successives par 16, lire les restes (0–15 → 0–F).
Ex. 250₁₀
250 ÷ 16 = 15 r10 → 15 = F, 10 = A → 0xFA

Hex → Déc : somme pondérée en base 16.
Ex. 0xFA = 15·16 + 10 = 250₁₀