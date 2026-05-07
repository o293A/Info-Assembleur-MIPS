# 📘 MIPS Assembly — Référence Complète

> Guide de référence complet pour l'assembleur MIPS32, classé par catégorie.  
> Inclut toutes les instructions natives, pseudo-instructions et appels système essentiels.

---

## 📑 Table des matières

- [Registres](#-registres)
- [Formats d'instruction](#-formats-dinstruction)
- [Gestion mémoire](#-gestion-mémoire)
- [Instructions Arithmétiques](#-instructions-arithmétiques)
- [Instructions Logiques](#-instructions-logiques)
- [Instructions de Décalage (Shift)](#-instructions-de-décalage-shift)
- [Instructions de Comparaison](#-instructions-de-comparaison)
- [Instructions de Branchement & Saut](#-instructions-de-branchement--saut)
- [Instructions de Chargement (Load)](#-instructions-de-chargement-load)
- [Instructions de Stockage (Store)](#-instructions-de-stockage-store)
- [Instructions de Multiplication / Division](#-instructions-de-multiplication--division)
- [Pseudo-Instructions](#-pseudo-instructions)
- [Appels Système (syscall)](#-appels-système-syscall)
- [Directives d'assemblage](#-directives-dassemblage)
- [Conventions d'appel de fonctions](#-conventions-dappel-de-fonctions)
- [Exemple complet](#-exemple-complet)

---

## 🗂 Registres

| Nom | Numéro | Utilisation | À sauvegarder |
|------------|--------|--------------------------------------|---------------|
| `$zero` | 0 | Constante 0 (toujours 0) | — |
| `$at` | 1 | Réservé à l'assembleur | — |
| `$v0–$v1` | 2–3 | Valeurs de retour de fonctions | non |
| `$a0–$a3` | 4–7 | Passage des 4 premiers paramètres | oui |
| `$t0–$t7` | 8–15 | Registres temporaires | non |
| `$s0–$s7` | 16–23 | Registres sauvegardés | **oui** |
| `$t8–$t9` | 24–25 | Registres temporaires supplémentaires | non |
| `$k0–$k1` | 26–27 | Réservé au noyau système | — |
| `$gp` | 28 | Pointeur global (données statiques) | oui |
| `$sp` | 29 | Pointeur de pile (Stack Pointer) | **oui** |
| `$fp` | 30 | Pointeur de frame | **oui** |
| `$ra` | 31 | Adresse de retour (`jal`) | **oui** |

> 💡 **Règle d'or :** les registres `$s0–$s7` et `$ra` doivent être sauvegardés dans la pile avant d'être utilisés dans une fonction.

---

## 📐 Formats d'instruction

```
Type R : [ op 6b | rs 5b | rt 5b | rd 5b | décal 5b | fonct 6b ]
Type I : [ op 6b | rs 5b | rt 5b | immédiat 16b              ]
Type J : [ op 6b | adresse 26b                               ]
```

| Type | Usage principal |
|------|----------------|
| **R** | Opérations registre à registre (add, sub, and…) |
| **I** | Immédiat, branchements, load/store |
| **J** | Sauts inconditionnels |

---

## 🗺 Gestion mémoire

```
0x00000000  ← réservé
0x00400000  ← segment texte (code)       ← PC démarre ici
0x10000000  ← segment données statiques  (.data)
0x10008000  ← $gp pointe ici
     ↕       données dynamiques (tas / heap)
0x7FFFFFFC  ← $sp — pile (grandit vers le bas)
```

---

## ➕ Instructions Arithmétiques

| Instruction | Exemple | Format | Description |
|-------------|---------|--------|-------------|
| `add` | `add $s0, $s1, $s2` | R | `$s0 = $s1 + $s2` — addition entière (déclenche une exception en cas d'overflow) |
| `addu` | `addu $s0, $s1, $s2` | R | `$s0 = $s1 + $s2` — addition sans gestion d'overflow |
| `addi` | `addi $s0, $s1, 10` | I | `$s0 = $s1 + 10` — addition avec immédiat signé |
| `addiu` | `addiu $s0, $s1, 10` | I | `$s0 = $s1 + 10` — addition immédiat sans overflow |
| `sub` | `sub $s0, $s1, $s2` | R | `$s0 = $s1 - $s2` — soustraction (avec exception overflow) |
| `subu` | `subu $s0, $s1, $s2` | R | `$s0 = $s1 - $s2` — soustraction sans gestion d'overflow |
| `mul` | `mul $s0, $s1, $s2` | R | `$s0 = $s1 * $s2` — multiplication (résultat 32 bits) |
| `neg` | `neg $s0, $s1` | pseudo | `$s0 = -$s1` — négation (équivaut à `sub $s0, $zero, $s1`) |
| `abs` | `abs $s0, $s1` | pseudo | `$s0 = |$s1|` — valeur absolue |

**Exemples :**
```mips
addi $t0, $zero, 5     # $t0 = 5
addi $t1, $zero, 3     # $t1 = 3
add  $t2, $t0, $t1     # $t2 = 8
sub  $t3, $t0, $t1     # $t3 = 2
```

---

## 🔣 Instructions Logiques

| Instruction | Exemple | Format | Description |
|-------------|---------|--------|-------------|
| `and` | `and $s0, $s1, $s2` | R | `$s0 = $s1 & $s2` — ET bit à bit |
| `andi` | `andi $s0, $s1, 0xFF` | I | `$s0 = $s1 & 0xFF` — ET avec immédiat (utile pour masquer des bits) |
| `or` | `or $s0, $s1, $s2` | R | `$s0 = $s1 \| $s2` — OU bit à bit |
| `ori` | `ori $s0, $s1, 0xFF` | I | `$s0 = $s1 \| 0xFF` — OU avec immédiat |
| `xor` | `xor $s0, $s1, $s2` | R | `$s0 = $s1 ^ $s2` — OU exclusif bit à bit |
| `xori` | `xori $s0, $s1, 0xFF` | I | `$s0 = $s1 ^ 0xFF` — XOR avec immédiat |
| `nor` | `nor $s0, $s1, $s2` | R | `$s0 = ~($s1 \| $s2)` — NON-OU bit à bit |
| `not` | `not $s0, $s1` | pseudo | `$s0 = ~$s1` — complément bit à bit (équivaut à `nor $s0, $s1, $zero`) |

**Exemples :**
```mips
ori  $t0, $zero, 0xFF   # $t0 = 0x000000FF
andi $t1, $t0, 0x0F     # $t1 = 0x0000000F  (garde les 4 bits bas)
xor  $t2, $t0, $t0      # $t2 = 0           (XOR sur soi-même = 0)
nor  $t3, $t0, $zero    # $t3 = ~$t0
```

---

## ↔ Instructions de Décalage (Shift)

| Instruction | Exemple | Format | Description |
|-------------|---------|--------|-------------|
| `sll` | `sll $s0, $s1, 4` | R | `$s0 = $s1 << 4` — décalage logique à gauche (×2ⁿ) |
| `srl` | `srl $s0, $s1, 4` | R | `$s0 = $s1 >> 4` — décalage logique à droite (÷2ⁿ, non signé) |
| `sra` | `sra $s0, $s1, 4` | R | `$s0 = $s1 >> 4` — décalage arithmétique à droite (conserve le signe) |
| `sllv` | `sllv $s0, $s1, $t0` | R | `$s0 = $s1 << $t0` — décalage gauche par un registre |
| `srlv` | `srlv $s0, $s1, $t0` | R | `$s0 = $s1 >> $t0` — décalage droit logique par un registre |
| `srav` | `srav $s0, $s1, $t0` | R | `$s0 = $s1 >> $t0` — décalage droit arithmétique par un registre |

**Exemples :**
```mips
addi $t0, $zero, 8
sll  $t1, $t0, 2   # $t1 = 32  (8 × 4 = 32, décalage gauche de 2)
srl  $t2, $t0, 1   # $t2 = 4   (8 ÷ 2 = 4,  décalage droit de 1)
sra  $t3, $t0, 1   # $t3 = 4   (idem mais signé)
```

---

## ⚖ Instructions de Comparaison

| Instruction | Exemple | Format | Description |
|-------------|---------|--------|-------------|
| `slt` | `slt $t0, $s1, $s2` | R | `$t0 = 1` si `$s1 < $s2` (signé), sinon `$t0 = 0` |
| `sltu` | `sltu $t0, $s1, $s2` | R | Idem mais comparaison **non signée** |
| `slti` | `slti $t0, $s1, 10` | I | `$t0 = 1` si `$s1 < 10` (signé) |
| `sltiu` | `sltiu $t0, $s1, 10` | I | Idem mais non signé |
| `seq` | `seq $t0, $s1, $s2` | pseudo | `$t0 = 1` si `$s1 == $s2` |
| `sne` | `sne $t0, $s1, $s2` | pseudo | `$t0 = 1` si `$s1 != $s2` |
| `sge` | `sge $t0, $s1, $s2` | pseudo | `$t0 = 1` si `$s1 >= $s2` |
| `sgt` | `sgt $t0, $s1, $s2` | pseudo | `$t0 = 1` si `$s1 > $s2` |
| `sle` | `sle $t0, $s1, $s2` | pseudo | `$t0 = 1` si `$s1 <= $s2` |

**Exemple :**
```mips
addi $t0, $zero, 5
addi $t1, $zero, 10
slt  $t2, $t0, $t1   # $t2 = 1 car 5 < 10
slt  $t3, $t1, $t0   # $t3 = 0 car 10 >= 5
```

---

## 🔀 Instructions de Branchement & Saut

| Instruction | Exemple | Format | Description |
|-------------|---------|--------|-------------|
| `beq` | `beq $t0, $t1, label` | I | Saute à `label` si `$t0 == $t1` |
| `bne` | `bne $t0, $t1, label` | I | Saute à `label` si `$t0 != $t1` |
| `blt` | `blt $t0, $t1, label` | pseudo | Saute si `$t0 < $t1` (signé) |
| `ble` | `ble $t0, $t1, label` | pseudo | Saute si `$t0 <= $t1` |
| `bgt` | `bgt $t0, $t1, label` | pseudo | Saute si `$t0 > $t1` |
| `bge` | `bge $t0, $t1, label` | pseudo | Saute si `$t0 >= $t1` |
| `beqz` | `beqz $t0, label` | pseudo | Saute si `$t0 == 0` |
| `bnez` | `bnez $t0, label` | pseudo | Saute si `$t0 != 0` |
| `bltz` | `bltz $t0, label` | I | Saute si `$t0 < 0` |
| `bgtz` | `bgtz $t0, label` | I | Saute si `$t0 > 0` |
| `blez` | `blez $t0, label` | I | Saute si `$t0 <= 0` |
| `bgez` | `bgez $t0, label` | I | Saute si `$t0 >= 0` |
| `j` | `j label` | J | Saut inconditionnel vers `label` |
| `jal` | `jal fonction` | J | Appel de fonction : `$ra = PC+4`, puis saute à `fonction` |
| `jr` | `jr $ra` | R | Saute à l'adresse contenue dans `$ra` (retour de fonction) |
| `jalr` | `jalr $ra, $t0` | R | Appel indirect : `$ra = PC+4`, saute à `$t0` |

**Exemples :**
```mips
# Boucle for i = 0 to 4
    addi $t0, $zero, 0     # i = 0
    addi $t1, $zero, 5     # limite = 5
boucle:
    beq  $t0, $t1, fin     # si i == 5, sortir
    addi $t0, $t0, 1       # i++
    j    boucle
fin:

# Appel de fonction
    jal  maFonction         # appel
    # ... suite du programme

maFonction:
    # corps de la fonction
    jr $ra                  # retour
```

---

## 📥 Instructions de Chargement (Load)

| Instruction | Exemple | Format | Description |
|-------------|---------|--------|-------------|
| `lw` | `lw $t0, 4($sp)` | I | Charge un **mot** (32 bits) depuis `Mém[$sp + 4]` dans `$t0` |
| `lh` | `lh $t0, 2($s0)` | I | Charge un **demi-mot** (16 bits) signé |
| `lhu` | `lhu $t0, 2($s0)` | I | Charge un demi-mot (16 bits) non signé |
| `lb` | `lb $t0, 0($s0)` | I | Charge un **octet** (8 bits) signé |
| `lbu` | `lbu $t0, 0($s0)` | I | Charge un octet non signé |
| `lui` | `lui $t0, 0xFF14` | I | Charge une valeur dans les **16 bits supérieurs** du registre |
| `la` | `la $t0, tableau` | pseudo | Charge l'**adresse** d'une étiquette dans `$t0` |
| `li` | `li $t0, 42` | pseudo | Charge une **constante** (immédiat 32 bits) dans `$t0` |

**Exemples :**
```mips
.data
val: .word 42

.text
la   $t0, val       # $t0 = adresse de val
lw   $t1, 0($t0)    # $t1 = Mém[adresse de val] = 42
li   $t2, 1000      # $t2 = 1000 (pseudo-instruction)
lui  $t3, 0x1234    # $t3 = 0x12340000
```

---

## 📤 Instructions de Stockage (Store)

| Instruction | Exemple | Format | Description |
|-------------|---------|--------|-------------|
| `sw` | `sw $t0, 4($sp)` | I | Stocke un **mot** (32 bits) en `Mém[$sp + 4]` |
| `sh` | `sh $t0, 2($s0)` | I | Stocke un **demi-mot** (16 bits) |
| `sb` | `sb $t0, 0($s0)` | I | Stocke un **octet** (8 bits) |

**Exemples :**
```mips
li   $t0, 99
sw   $t0, 0($s0)    # Mém[$s0] = 99

li   $t1, 0xAB
sb   $t1, 2($s0)    # stocke l'octet 0xAB en Mém[$s0 + 2]
```

---

## ✖ Instructions de Multiplication / Division

| Instruction | Exemple | Format | Description |
|-------------|---------|--------|-------------|
| `mul` | `mul $s0, $s1, $s2` | R | `$s0 = $s1 × $s2` (résultat 32 bits bas) |
| `mult` | `mult $s1, $s2` | R | Résultat 64 bits → stocké dans `HI:LO` |
| `multu` | `multu $s1, $s2` | R | Idem non signé |
| `div` | `div $s1, $s2` | R | `LO = $s1 / $s2`, `HI = $s1 % $s2` (signé) |
| `divu` | `divu $s1, $s2` | R | Idem non signé |
| `mflo` | `mflo $s0` | R | Copie le registre `LO` dans `$s0` (quotient) |
| `mfhi` | `mfhi $s0` | R | Copie le registre `HI` dans `$s0` (reste) |
| `mtlo` | `mtlo $s0` | R | Copie `$s0` dans `LO` |
| `mthi` | `mthi $s0` | R | Copie `$s0` dans `HI` |
| `rem` | `rem $s0, $s1, $s2` | pseudo | `$s0 = $s1 % $s2` (reste de la division) |

**Exemples :**
```mips
# Division : 17 / 5
li    $t0, 17
li    $t1, 5
div   $t0, $t1
mflo  $t2           # $t2 = 3  (quotient)
mfhi  $t3           # $t3 = 2  (reste)

# Multiplication 64 bits
li    $t0, 1000000
li    $t1, 1000000
mult  $t0, $t1
mflo  $t2           # 32 bits bas du résultat
mfhi  $t3           # 32 bits hauts du résultat
```

---

## 🧩 Pseudo-Instructions

> Les pseudo-instructions n'existent pas réellement dans le jeu d'instructions MIPS. L'assembleur les traduit automatiquement en une ou plusieurs instructions natives.

| Instruction | Exemple | Traduit en | Description |
|-------------|---------|------------|-------------|
| `li` | `li $t0, 42` | `addi $t0, $zero, 42` | Charge une constante 32 bits |
| `li` (grand) | `li $t0, 0x12345678` | `lui + ori` | Charge un immédiat 32 bits |
| `la` | `la $t0, label` | `lui + ori` | Charge l'adresse d'une étiquette |
| `move` | `move $t0, $t1` | `addu $t0, $t1, $zero` | Copie un registre dans un autre |
| `not` | `not $t0, $t1` | `nor $t0, $t1, $zero` | Complément bit à bit |
| `neg` | `neg $t0, $t1` | `sub $t0, $zero, $t1` | Négation entière |
| `abs` | `abs $t0, $t1` | plusieurs instructions | Valeur absolue |
| `beqz` | `beqz $t0, label` | `beq $t0, $zero, label` | Branche si égal à zéro |
| `bnez` | `bnez $t0, label` | `bne $t0, $zero, label` | Branche si différent de zéro |
| `blt` | `blt $t0, $t1, label` | `slt + bne` | Branche si inférieur |
| `bge` | `bge $t0, $t1, label` | `slt + beq` | Branche si supérieur ou égal |
| `bgt` | `bgt $t0, $t1, label` | `slt + bne` (registres inversés) | Branche si strictement supérieur |
| `ble` | `ble $t0, $t1, label` | `slt + beq` (inversés) | Branche si inférieur ou égal |
| `nop` | `nop` | `sll $zero, $zero, 0` | No-operation (ne fait rien) |
| `rem` | `rem $t0, $t1, $t2` | `div + mfhi` | Reste de division |
| `mul` | `mul $t0, $t1, $t2` | `mult + mflo` | Multiplication 32 bits |

**Exemples :**
```mips
li    $t0, 100         # $t0 = 100
move  $t1, $t0         # $t1 = $t0 (copie)
neg   $t2, $t0         # $t2 = -100
not   $t3, $t0         # $t3 = ~100

beqz  $t0, fin         # saute si $t0 == 0
blt   $t0, $t1, label  # saute si $t0 < $t1
```

---

## 📞 Appels Système (syscall)

> Placer le code de service dans `$v0`, les arguments dans `$a0`/`$a1`, puis exécuter `syscall`.

| Service | `$v0` | Arguments | Valeur de retour |
|---------|-------|-----------|-----------------|
| Afficher un entier | `1` | `$a0` = entier | — |
| Afficher un flottant | `2` | `$f12` = float | — |
| Afficher un double | `3` | `$f12` = double | — |
| Afficher une chaîne | `4` | `$a0` = adresse chaîne | — |
| Lire un entier | `5` | — | `$v0` = entier lu |
| Lire un flottant | `6` | — | `$f0` = float lu |
| Lire un double | `7` | — | `$f0` = double lu |
| Lire une chaîne | `8` | `$a0` = buffer, `$a1` = longueur | — |
| Allouer mémoire (sbrk) | `9` | `$a0` = nb octets | `$v0` = adresse |
| Terminer le programme | `10` | — | — |
| Afficher un caractère | `11` | `$a0` = caractère (ASCII) | — |
| Lire un caractère | `12` | — | `$v0` = caractère lu |
| Terminer avec code | `17` | `$a0` = code retour | — |

**Exemples :**
```mips
# --- Afficher un entier ---
li    $v0, 1
li    $a0, 42
syscall                # affiche : 42

# --- Afficher une chaîne ---
.data
msg: .asciiz "Bonjour MIPS !\n"
.text
li    $v0, 4
la    $a0, msg
syscall

# --- Lire un entier ---
li    $v0, 5
syscall                # $v0 contient l'entier lu
move  $s0, $v0         # on le sauvegarde

# --- Afficher un caractère ---
li    $v0, 11
li    $a0, 65          # 65 = 'A' en ASCII
syscall

# --- Terminer proprement ---
li    $v0, 10
syscall
```

---

## 📝 Directives d'assemblage

| Directive | Exemple | Description |
|-----------|---------|-------------|
| `.data` | `.data` | Début du segment de données statiques |
| `.text` | `.text` | Début du segment de code |
| `.globl` | `.globl main` | Déclare une étiquette globale (accessible depuis d'autres fichiers) |
| `.word` | `.word 1, 2, 3` | Alloue un ou plusieurs mots de 32 bits |
| `.half` | `.half 5` | Alloue un demi-mot de 16 bits |
| `.byte` | `.byte 0x41` | Alloue un octet |
| `.ascii` | `.ascii "Hello"` | Chaîne de caractères **sans** `\0` terminal |
| `.asciiz` | `.asciiz "Hello"` | Chaîne de caractères **avec** `\0` terminal (recommandé) |
| `.float` | `.float 3.14` | Alloue un flottant 32 bits |
| `.double` | `.double 3.14` | Alloue un double 64 bits |
| `.space` | `.space 64` | Réserve 64 octets (initialisés à 0) |
| `.align` | `.align 2` | Aligne sur une frontière de 2² = 4 octets |
| `.eqv` | `.eqv TAILLE, 10` | Définit une constante symbolique (comme `#define`) |

**Exemple :**
```mips
.data
n:       .word   100
msg:     .asciiz "Résultat : "
buffer:  .space  256
tableau: .word   1, 2, 3, 4, 5

.text
.globl main
main:
    la   $t0, tableau
    lw   $t1, 0($t0)     # $t1 = tableau[0] = 1
    lw   $t2, 4($t0)     # $t2 = tableau[1] = 2  (offset +4 par mot)
```

---

## 📋 Conventions d'appel de fonctions

### Règles générales
- La pile **croît vers le bas** : on soustrait à `$sp` pour allouer, on ajoute pour libérer
- Les déplacements dans la pile sont toujours des **multiples de 4 octets**
- Les **4 premiers paramètres** sont passés par `$a0–$a3`; les suivants par la pile
- La valeur de retour est dans `$v0` (64 bits : `$v1:$v0`)

### Registres à sauvegarder (callee-saved)
`$s0–$s7`, `$ra`, `$fp`, `$sp`, `$gp`

### Registres non sauvegardés (caller-saved)
`$t0–$t9`, `$a0–$a3`, `$v0–$v1`

### Squelette standard d'une fonction

```mips
maFonction:
    # --- Prologue ---
    addi $sp, $sp, -12    # allouer 3 mots sur la pile
    sw   $ra, 8($sp)      # sauvegarder $ra
    sw   $s0, 4($sp)      # sauvegarder $s0
    sw   $s1, 0($sp)      # sauvegarder $s1

    # --- Corps de la fonction ---
    move $s0, $a0          # utiliser les arguments
    # ... code ici ...

    # --- Épilogue ---
    lw   $ra, 8($sp)       # restaurer $ra
    lw   $s0, 4($sp)       # restaurer $s0
    lw   $s1, 0($sp)       # restaurer $s1
    addi $sp, $sp, 12      # libérer la pile
    jr   $ra               # retour à l'appelant
```

### Visualisation de la pile

```
Adresses hautes
┌─────────────────┐
│  argument 5+    │ ← passé par la pile si > 4 args
│  argument 6     │
├─────────────────┤ ← $fp (frame pointer)
│  $ra sauvegardé │
│  $s0 sauvegardé │
│  $s1 sauvegardé │
│  variables loc. │
└─────────────────┘ ← $sp (stack pointer)
Adresses basses
```

---

## 💡 Exemple complet

Programme MIPS calculant la somme des entiers de 1 à N, lus depuis le clavier :

```mips
# ============================================================
# Calcul de la somme 1 + 2 + ... + N
# ============================================================

.data
prompt:  .asciiz "Entrez N : "
result:  .asciiz "Somme = "
newline: .asciiz "\n"

.text
.globl main

main:
    # Afficher le prompt
    li   $v0, 4
    la   $a0, prompt
    syscall

    # Lire N
    li   $v0, 5
    syscall
    move $s0, $v0       # $s0 = N

    # Appel de la fonction somme
    move $a0, $s0
    jal  somme          # $v0 = somme(N)
    move $s1, $v0       # $s1 = résultat

    # Afficher "Somme = "
    li   $v0, 4
    la   $a0, result
    syscall

    # Afficher le résultat
    li   $v0, 1
    move $a0, $s1
    syscall

    # Saut de ligne
    li   $v0, 4
    la   $a0, newline
    syscall

    # Quitter
    li   $v0, 10
    syscall

# ============================================================
# Fonction : somme($a0) → $v0
# Calcule 1 + 2 + ... + n  de façon itérative
# ============================================================
somme:
    addi $sp, $sp, -8
    sw   $ra, 4($sp)
    sw   $s0, 0($sp)

    move $s0, $a0        # s0 = n
    li   $v0, 0          # v0 = accumulateur = 0
    li   $t0, 1          # t0 = i = 1

boucle:
    bgt  $t0, $s0, fin   # si i > n, sortir
    add  $v0, $v0, $t0   # accumulateur += i
    addi $t0, $t0, 1     # i++
    j    boucle

fin:
    lw   $ra, 4($sp)
    lw   $s0, 0($sp)
    addi $sp, $sp, 8
    jr   $ra
```

---

## 🔖 Aide-mémoire rapide

```
Opération           Instruction         Note
─────────────────────────────────────────────────────────────
reg = constante     li $t0, val         pseudo
reg = reg           move $t0, $t1       pseudo
reg = reg + reg     add $t0, $t1, $t2
reg = reg + imm     addi $t0, $t1, imm
reg = Mém[adr]      lw $t0, offset($base)
Mém[adr] = reg      sw $t0, offset($base)
si a == b           beq $t0, $t1, lbl
si a != b           bne $t0, $t1, lbl
si a < b            blt $t0, $t1, lbl   pseudo
saut incond.        j label
appel fonction      jal fonction
retour fonction     jr $ra
afficher entier     li $v0,1 + li $a0,val + syscall
afficher chaîne     li $v0,4 + la $a0,str + syscall
lire entier         li $v0,5 + syscall  → $v0
quitter             li $v0,10 + syscall
```

---

*Référence MIPS32 — Architecture RISC 32 bits | Compatible SPIM / MARS / QtSPIM*
