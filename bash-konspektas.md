# Bash konspektas

Trumpas visų Bash simbolių ir konstrukcijų vadovas: ką kiekvienas daro, kodėl jis reikalingas ir kaip jį rašyti.

---

## Turinys

1. [Skripto skeletas](#1-skripto-skeletas)
2. [Kintamieji](#2-kintamieji)
3. [Kabutės](#3-kabutės)
4. [Specialūs `$` kintamieji](#4-specialūs--kintamieji)
5. [Skliaustai: `$( )`, `$(( ))`, `${ }`, `( )`, `(( ))`](#5-skliaustai)
6. [Išėjimo kodai](#6-išėjimo-kodai)
7. [Nukreipimai: `>`, `>>`, `<`, `>&2`, `|`](#7-nukreipimai)
8. [Komandų jungimas: `;`, `&&`, `||`](#8-komandų-jungimas)
9. [Sąlyga `if`](#9-sąlyga-if)
10. [Testai: `[ ]` ir `[[ ]]`](#10-testai--ir-)
11. [Ciklai: `for` ir `while`](#11-ciklai)
12. [Failo skaitymas eilutė po eilutės](#12-failo-skaitymas-eilutė-po-eilutės)
13. [Funkcijos](#13-funkcijos)
14. [Įvestis iš vartotojo: `read`](#14-įvestis-read)
15. [`case`](#15-case)
16. [Šablonai: `*`, `?`, `[ ]`](#16-šablonai)
17. [Keliai: `~`, `.`, `..`, `/`, `./`](#17-keliai)
18. [Paleidimas ir tikrinimas](#18-paleidimas-ir-tikrinimas)
19. [Dažniausios klaidos](#19-dažniausios-klaidos)
20. [Šablonai užduotims](#20-šablonai-užduotims)

---

## 1. Skripto skeletas

```bash
#!/usr/bin/env bash
set -euo pipefail

# komentaras
echo "Labas"
```

| Eilutė | Ką daro | Kodėl |
|---|---|---|
| `#!/usr/bin/env bash` | **shebang**: nurodo, kuo vykdyti failą | Mac terminalas yra zsh; be šios eilutės skriptas gali elgtis kitaip |
| `#!/bin/bash` | tas pats, bet tiksli vieta | Linux serveriuose bash visada ten; `env` variantas lankstesnis |
| `set -e` | sustoja ties pirma klaida | kad nevykdytų tolesnių žingsnių su sugadintais duomenimis |
| `set -u` | sustoja, jei naudojamas nenustatytas kintamasis | rašybos klaida `$vrdas` neliks nepastebėta |
| `set -o pipefail` | klaida vamzdyje `a \| b` laikoma klaida | kitaip svarbus tik paskutinės komandos rezultatas |
| `#` | komentaras: Bash jo nevykdo | paaiškinimai žmonėms |

> ⚠️ Rašoma `#!`, ne `!#`. Sukeitus simbolius eilutė tampa paprastu komentaru.

---

## 2. Kintamieji

```bash
vardas=Ona              # priskyrimas: BE tarpų aplink =
echo "$vardas"          # naudojimas: su $
echo "${vardas}_2026"   # riestiniai skliaustai, kai šalia yra tekstas
```

| Rašai | Rezultatas | Kodėl |
|---|---|---|
| `vardas=Ona` | ✅ | teisinga |
| `vardas = Ona` | ❌ `command not found` | Bash mano, kad `vardas` yra komanda |
| `"$vardas_2026"` | ❌ tuščia | Bash ieško kintamojo `vardas_2026` |
| `"${vardas}_2026"` | ✅ `Ona_2026` | `{}` parodo, kur baigiasi kintamojo vardas |

### `local`

```bash
greet() {
  local name="$1"   # galioja tik funkcijos viduje
}
```

Kintamasis nesusimaišo su tokio pat pavadinimo kintamuoju už funkcijos ribų.

### `export`

```bash
export PROJEKTO_VARDAS=visas
```

- Be `export` kintamasis galioja tik tame apvalkale.
- Su `export` jį mato ir **vaikiniai procesai** (paleisti skriptai).
- Kitas terminalo langas jo nemato: kiekvienas langas yra atskiras procesas.
- Kad kintamasis galiotų visada, jį reikia įrašyti į `~/.zshrc` (Mac) arba `~/.bashrc` (Linux).

---

## 3. Kabutės

| Kabutės | Pavyzdys | Kas nutinka |
|---|---|---|
| `"dvigubos"` | `"Labas, $vardas"` | kintamieji **išskleidžiami**, tarpai išsaugomi |
| `'viengubos'` | `'Labas, $vardas'` | **viskas pažodžiui**, `$vardas` lieka tekstu |
| be kabučių | `echo $vardas` | tarpai suskaido reikšmę į kelis žodžius, `*` išskleidžiamas |

**Taisyklė:** kintamąjį visada rašyk dvigubose kabutėse: `"$vardas"`.

```bash
vardas="Ana Marija"
for x in $vardas; do echo "$x"; done     # Ana / Marija  (2 kartai) ❌
for x in "$vardas"; do echo "$x"; done   # Ana Marija    (1 kartas) ✅
```

> ⚠️ Terminale (ne skripte) `!` dvigubose kabutėse gali sukelti `event not found` arba `dquote>`. Išeitis: `Ctrl+C`. Skripto faile `!` veikia normaliai.

### `\` (backslash)

Panaikina kito simbolio specialią reikšmę: `echo "Kaina: \$5"` → `Kaina: $5`.

---

## 4. Specialūs `$` kintamieji

| Simbolis | Reikšmė | Pavyzdys (`./s.sh ona jonas`) |
|---|---|---|
| `$0` | skripto pavadinimas | `./s.sh` |
| `$1`, `$2`… | 1-as, 2-as argumentas | `ona`, `jonas` |
| `$#` | argumentų **skaičius** | `2` |
| `"$@"` | **visi** argumentai, kiekvienas atskirai | `ona` `jonas` |
| `$*` | visi argumentai kaip vienas tekstas | `ona jonas` |
| `$?` | paskutinės komandos **išėjimo kodas** | `0` |

**Kodėl `"$@"`, o ne `$*`:** `./s.sh "Ada Lovelace" Jonas`
- `"$@"` → 2 argumentai: `Ada Lovelace`, `Jonas` ✅
- `$*` → 3 žodžiai: `Ada`, `Lovelace`, `Jonas` ❌

### Numatytoji reikšmė `${1:-...}`

```bash
name="${1:-stranger}"   # jei $1 tuščias arba nėra → "stranger"
dir="${1:-.}"           # jei nėra → dabartinis aplankas
count="${1:-5}"         # jei nėra → 5
safe="${1:-}"           # jei nėra → tuščia (apsauga nuo set -u)
```

Kartu tai apsaugo nuo `set -u` klaidos `unbound variable`.

### Terminale: `set --`

```bash
set -- ona jonas   # imituoja argumentus, kad galėtum išbandyti $1, $#, "$@"
```

---

## 5. Skliaustai

| Rašai | Pavadinimas | Ką daro | Pavyzdys |
|---|---|---|---|
| `$( )` | komandos pakeitimas | įstato komandos **rezultatą** | `data=$(date +%F)` |
| `$(( ))` | aritmetika | **apskaičiuoja** ir grąžina skaičių | `x=$((x + 1))` |
| `(( ))` | aritmetinė sąlyga | grąžina tiesa/netiesa | `if (( n % 2 == 0 ))` |
| `${ }` | kintamojo išskleidimas | kintamasis, numatytoji reikšmė | `${name}`, `${1:-5}` |
| `( )` | subprocesas | vykdo atskirai, nekeičia dabartinio apvalkalo | `(cd docs && ls)` |
| `( )` po `=` | masyvas | sąrašas | `vardai=(ona jonas)` |
| `{ }` | komandų grupė / funkcijos kūnas | | `greet() { ... }` |
| `[ ]` | testas (senas) | sąlyga | `[ -f failas ]` |
| `[[ ]]` | testas (Bash) | sąlyga, saugesnė | `[[ -d $dir ]]` |

### Aritmetika

| Operatorius | Reikšmė | Pavyzdys |
|---|---|---|
| `+ - * /` | sudėtis, atimtis, daugyba, sveikoji dalyba | `$((7 / 2))` → `3` |
| `%` | liekana | `$((7 % 2))` → `1` |
| `==`, `!=`, `<`, `>`, `<=`, `>=` | palyginimas **tik** `(( ))` viduje | `(( n > 0 ))` |

`(( ))` ir `$(( ))` viduje `$` prieš kintamąjį rašyti nebūtina.

> ⚠️ **Rašyk `x=$((x + 1))`, ne `((x++))`.** Kai `x` yra 0, `((x++))` grąžina kodą 1, ir su `set -e` naujesnis Bash tyliai sustabdo skriptą. Mac Bash 3.2 taip nesielgia, todėl skirtingose sistemose rezultatas skirtųsi.

> ⚠️ Skaičius, prasidedantis `0` (pvz., `08`), Bash laikomas aštuntainiu → klaida. Sprendimas: `$((10#$n))`.

### Masyvai

```bash
vardai=(ona jonas rasa)
for v in "${vardai[@]}"; do echo "$v"; done   # visi nariai
sarasas=("$@")                                 # masyvas iš argumentų
```

Mac Bash 3.2 nepalaiko `mapfile`, `declare -A`, `${var,,}`. Jų nenaudok, jei skriptas turi veikti abiejose sistemose.

---

## 6. Išėjimo kodai

| Kodas | Reikšmė (kurso susitarimas) |
|---|---|
| `0` | sėkmė |
| `1` | klaida |
| `2` | bloga įvestis |

```bash
exit 1               # skripte: baigti su kodu 1
echo $?              # parodyti paskutinės komandos kodą
(exit 2); echo $?    # terminale: išbandyti, neuždarant lango
```

- `$?` tikrink **iškart** po komandos. Bet kuri kita komanda jį perrašo.
- Terminale `exit` uždaro langą, todėl ten naudok `(exit 2)`.
- **Kodėl tai svarbu:** CI/CD sistemos (GitHub Actions), `&&` ir kiti skriptai sprendžia pagal kodą, o ne pagal tekstą. Ne 0 reiškia raudoną žingsnį.

---

## 7. Nukreipimai

Kiekviena programa turi 3 srautus:

| Nr. | Pavadinimas | Kas ten |
|---|---|---|
| 0 | stdin | įvestis |
| 1 | stdout | normalus rezultatas |
| 2 | stderr | klaidos |

| Rašai | Ką daro |
|---|---|
| `> failas` | stdout į failą (**perrašo**) |
| `>> failas` | stdout į failą (**prideda** gale) |
| `< failas` | failas tampa komandos įvestimi |
| `>&2` | stdout nukreipiamas į stderr (klaidos žinutei) |
| `2> failas` | stderr į failą |
| `2>&1` | stderr ten pat, kur stdout |
| `>/dev/null` | išmesti (juodoji skylė) |
| `>/dev/null 2>&1` | paslėpti viską |
| `a \| b` | **vamzdis**: `a` rezultatas tampa `b` įvestimi |

```bash
echo "Klaida: failas nerastas" >&2         # klaida į stderr
./skriptas.sh > rezultatas.txt             # klaidos vis tiek matysis ekrane
command -v ls >/dev/null 2>&1              # tik patikrinti, nieko nerodyti
echo "Labas" | cowsay                      # vamzdis
```

> ⚠️ `>&2` rašomas **be tarpų**. `> &2` → `syntax error near unexpected token '&'`.

**Kodėl klaidos eina į stderr:** taip jos neatsiduria tarp gerų rezultatų. Testas tikrina, kad klaidos atveju stdout būtų tuščias.

---

## 8. Komandų jungimas

| Rašai | Reikšmė | Pavyzdys |
|---|---|---|
| `a ; b` | vykdyk `a`, tada `b` **bet kokiu atveju** | `./s.sh; echo $?` |
| `a && b` | `b` tik jei `a` **pavyko** (kodas 0) | `mkdir -p x && cd x` |
| `a \|\| b` | `b` tik jei `a` **nepavyko** | `cd x \|\| exit 1` |
| `a &` | vykdyk fone | `sleep 10 &` |

---

## 9. Sąlyga `if`

```bash
if [ "$#" -lt 1 ]; then
  echo "nėra argumentų" >&2
  exit 2
elif [ "$1" = "help" ]; then
  echo "pagalba"
else
  echo "yra: $1"
fi
```

| Dalis | Reikšmė |
|---|---|
| `if` | jei |
| `then` | tada |
| `elif` | kitu atveju, jei |
| `else` | kitu atveju |
| `fi` | pabaiga (`if` atvirkščiai) |
| `;` prieš `then` | reikalingas, kai `then` toje pačioje eilutėje |

Tikrinama iš eilės: vykdoma pirma tinkama šaka, kitos praleidžiamos.

---

## 10. Testai `[ ]` ir `[[ ]]`

> ⚠️ Tarpai aplink `[`, `]`, `[[`, `]]` **privalomi**. `[` yra komanda, o `]` yra jos paskutinis argumentas.

### Skaičiai

| Testas | Reikšmė | Angliškai |
|---|---|---|
| `-eq` | lygu | equal |
| `-ne` | nelygu | not equal |
| `-lt` | mažiau | less than |
| `-le` | mažiau arba lygu | less or equal |
| `-gt` | daugiau | greater than |
| `-ge` | daugiau arba lygu | greater or equal |

> ⚠️ `[ ]` viduje `<` ir `>` reiškia **nukreipimą**, ne palyginimą. Skaičiams naudok `-lt`, `-gt` arba `(( ))`.

### Tekstas

| Testas | Reikšmė |
|---|---|
| `=` | tekstas lygus |
| `!=` | tekstas nelygus |
| `-z "$x"` | tekstas tuščias (zero) |
| `-n "$x"` | tekstas netuščias (non-zero) |
| `=~` | atitinka reguliariąją išraišką (tik `[[ ]]`) |

### Failai

| Testas | Reikšmė |
|---|---|
| `-f` | yra paprastas failas |
| `-d` | yra aplankas |
| `-e` | egzistuoja (bet kas) |
| `-x` | vykdomas |
| `-r` | skaitomas |
| `-s` | netuščias failas |

### Logika

| Rašai | Reikšmė |
|---|---|
| `!` | ne |
| `&&` | ir (`[[ ]]` viduje) |
| `\|\|` | arba (`[[ ]]` viduje) |

### `[ ]` ar `[[ ]]`?

| | `[ ]` | `[[ ]]` |
|---|---|---|
| Kur veikia | visur (sh, bash, zsh) | tik Bash ir zsh |
| Kintamieji be kabučių | ❌ pavojinga | ✅ saugu |
| `=~` regex | ❌ | ✅ |
| `&&`, `\|\|` viduje | ❌ | ✅ |

Bash skriptuose patogiau `[[ ]]`. Abu variantai teisingi.

### Reguliarioji išraiška: sveikasis skaičius

```bash
if [[ $n =~ ^-?[0-9]+$ ]]; then echo "skaičius"; fi
```

| Dalis | Reikšmė |
|---|---|
| `^` | pradžia |
| `-?` | minusas, kurio gali ir nebūti |
| `[0-9]` | vienas skaitmuo |
| `+` | vienas ar daugiau |
| `$` | pabaiga |

### Ar programa įdiegta

```bash
if command -v git >/dev/null 2>&1; then echo "OK"; else echo "TRŪKSTA"; fi
```

---

## 11. Ciklai

### `for`: kai žinai **sąrašą**

```bash
for vardas in "$@"; do
  echo "Sveiki, $vardas"
done

for item in "$dir"/*; do      # kiekvienas aplanko elementas
  [[ -f $item ]] && echo "failas: $item"
done
```

### `while`: kai kartoji, **kol** sąlyga teisinga

```bash
count=3
while [ "$count" -gt 0 ]; do
  echo "$count"
  count=$((count - 1))        # BŪTINA keisti, kitaip ciklas begalinis
done
echo "Liftoff!"
```

| Žodis | Reikšmė |
|---|---|
| `do` | pradžia |
| `done` | pabaiga |
| `break` | nutraukti ciklą |
| `continue` | pereiti prie kito rato |

Begalinį ciklą sustabdo `Ctrl+C`.

### Skaitiklis

```bash
kiekis=0
for v in "$@"; do
  kiekis=$((kiekis + 1))
done
echo "Iš viso: $kiekis"
```

---

## 12. Failo skaitymas eilutė po eilutės

```bash
while IFS= read -r eilute || [ -n "$eilute" ]; do
  echo "Perskaityta: $eilute"
done < "vardai.txt"
```

| Dalis | Ką daro | Kodėl |
|---|---|---|
| `IFS=` | tuščias skirtukas | `read` nenukerpa tarpų pradžioje ir pabaigoje |
| `read -r` | `\` lieka paprastu simboliu | kitaip `\n` faile būtų sugadintas |
| `\|\| [ -n "$eilute" ]` | apdoroja paskutinę eilutę be `\n` | kitaip ji būtų praleista |
| `< "failas"` | failas tampa ciklo įvestimi | kiekvienas `read` paima vieną eilutę |

**Kodėl ne `for x in $(cat failas)`:** toks ciklas skaido pagal tarpus, ne pagal eilutes. `Ana Marija` taptų dviem vardais.

**`IFS`** (Internal Field Separator) yra simboliai, pagal kuriuos Bash skaido tekstą. Numatytoji reikšmė: tarpas, tabuliacija ir nauja eilutė. `IFS=` prieš `read` galioja tik tai vienai komandai.

```bash
printf "  Ana  \n" | while read -r v; do echo "[$v]"; done       # [Ana]
printf "  Ana  \n" | while IFS= read -r v; do echo "[$v]"; done  # [  Ana  ]
```

---

## 13. Funkcijos

```bash
greet() {
  local name="$1"
  echo "Labas, ${name}!"
}

greet "Ona"                    # kvietimas: be skliaustų
rez="$(greet "Jonas")"         # išvestis į kintamąjį
```

- Funkcijos viduje `$1`, `$2`, `$#` yra **funkcijos** argumentai, ne skripto.
- `return 0` / `return 1` grąžina kodą iš funkcijos (`exit` nutrauktų visą skriptą).
- Funkcija turi būti aprašyta **prieš** ją kviečiant.

---

## 14. Įvestis: `read`

```bash
read -r -p "Įvesk vardą: " vardas
echo "Labas, $vardas!"
```

| Parinktis | Reikšmė |
|---|---|
| `-p "tekstas"` | klausimas toje pačioje eilutėje |
| `-r` | `\` nėra specialus simbolis |
| `-s` | slaptai (slaptažodžiams) |

> ⚠️ zsh terminale `read -p` reiškia ką kita. Todėl skriptui reikalingas bash shebang.

---

## 15. `case`

Daug palyginimų vienoje vietoje:

```bash
case "$1" in
  start) echo "Paleidžiu" ;;
  stop)  echo "Stabdau" ;;
  ''|*[!0-9]*) echo "Ne skaičius" >&2; exit 2 ;;
  *)     echo "Nežinoma komanda" >&2; exit 1 ;;
esac
```

| Dalis | Reikšmė |
|---|---|
| `)` | variantas baigiasi |
| `;;` | šakos pabaiga |
| `\|` | arba |
| `*` | visa kita |
| `esac` | pabaiga (`case` atvirkščiai) |

---

## 16. Šablonai

| Simbolis | Atitinka | Pavyzdys |
|---|---|---|
| `*` | bet kokį tekstą | `*.txt` – visi .txt failai |
| `?` | vieną simbolį | `failas?.sh` |
| `[abc]` | vieną iš išvardytų | `[0-9]` – skaitmuo |
| `[!abc]` | bet kurį, išskyrus išvardytus | `[!0-9]` – ne skaitmuo |

- `*` nerodo paslėptų failų (prasidedančių `.`).
- Tuščiame aplanke `"$dir"/*` lieka tekstu `dir/*`, todėl cikle visada tikrink `-f` / `-d`.
- `*` kabutėse (`"*"`) yra tiesiog žvaigždutės simbolis.

---

## 17. Keliai

| Simbolis | Reikšmė |
|---|---|
| `~` | namų aplankas (`/Users/vardas`) |
| `.` | dabartinis aplankas |
| `..` | aukštesnis aplankas |
| `/` | šaknis arba skirtukas kelyje |
| `./skriptas.sh` | paleisti iš dabartinio aplanko |

**Kodėl `./`:** dabartinis aplankas nėra PATH sąraše, todėl be `./` gausi `command not found`. Tai apsauga, kad netyčia nepaleistum svetimo failo tokiu pačiu pavadinimu.

---

## 18. Paleidimas ir tikrinimas

| Komanda | Ką daro |
|---|---|
| `chmod +x s.sh` | suteikia vykdymo teisę (vieną kartą) |
| `./s.sh` | paleidžia (reikia `+x` ir shebang) |
| `bash s.sh` | paleidžia per bash (`+x` nereikia) |
| `bash -n s.sh` | tikrina **sintaksę** nevykdydamas (tylu = gerai) |
| `bash -x s.sh` | vykdo ir rodo **kiekvieną** eilutę (klaidų paieškai) |
| `echo $?` | paskutinės komandos kodas |
| `cat s.sh` / `bat s.sh` | parodo failo turinį (`bat` – su eilučių numeriais) |

### Testo `❌` skaitymas

```
❌ no argument -> exit 1
   expected (exit 1):
   got      (exit 0): Usage: ...
```

- `expected` – ko testas tikėjosi.
- `got` – ką padarė tavo skriptas.
- Šiame pavyzdyje žinutė pateko į stdout (trūksta `>&2`) ir trūksta `exit 1`.

---

## 19. Dažniausios klaidos

| Klaida | Priežastis | Taisymas |
|---|---|---|
| `command not found` po `x = 5` | tarpai aplink `=` | `x=5` |
| `[: missing ']'` | nėra tarpo prieš `]` | `[ "$x" ]` |
| `-r: command not found` | `IFS=read` be tarpo | `IFS= read -r` |
| `syntax error near '&'` | `> &2` | `>&2` |
| `unbound variable` | `$1` be argumento su `set -u` | `${1:-}` arba pirmiau tikrink `$#` |
| `Permission denied` | nėra vykdymo teisės | `chmod +x s.sh` |
| `command not found` (savo skriptui) | trūksta `./` | `./s.sh` |
| `event not found` / `dquote>` | `!` terminale | `Ctrl+C`; skripte veikia |
| skriptas tyliai sustoja | `((x++))` su `set -e` | `x=$((x + 1))` |
| `value too great for base` | skaičius su `0` priekyje | `$((10#$n))` |
| ciklas nesibaigia | nekeičiamas skaitiklis | `count=$((count - 1))` |
| `Cannot open file for writing` (nano) | aplanko nėra | `mkdir -p aplankas` |
| keistos eilutės failo gale | įklijuota du kartus | ištrinti arba `rm` ir parašyti iš naujo |

---

## 20. Šablonai užduotims

### Argumentas su numatytąja reikšme

```bash
#!/usr/bin/env bash
set -euo pipefail

name="${1:-stranger}"
echo "Hello, ${name}!"
```

### Įvesties tikrinimas su skirtingais kodais

```bash
#!/usr/bin/env bash
set -euo pipefail

if [ "$#" -lt 1 ]; then
  echo "Usage: $0 <number>" >&2
  exit 1
fi

n="$1"
if ! [[ $n =~ ^-?[0-9]+$ ]]; then
  echo "Error: '$n' is not a number" >&2
  exit 2
fi

if (( n % 2 == 0 )); then echo "$n is even"; else echo "$n is odd"; fi
```

### Atgalinis skaičiavimas su `while`

```bash
count="${1:-5}"
while [ "$count" -gt 0 ]; do
  echo "$count"
  count=$((count - 1))
done
echo "Liftoff!"
```

### Failų ir aplankų skaičiavimas su `for`

```bash
dir="${1:-.}"
[[ -d $dir ]] || { echo "Error: '$dir' is not a directory" >&2; exit 1; }

files=0; dirs=0
for item in "$dir"/*; do
  if [[ -f $item ]]; then files=$((files + 1))
  elif [[ -d $item ]]; then dirs=$((dirs + 1))
  fi
done
echo "Files: $files"
echo "Directories: $dirs"
```

### Failo skaitymas

```bash
failas="vardai.txt"
[ -f "$failas" ] || { echo "Klaida: $failas nerastas" >&2; exit 1; }

while IFS= read -r vardas || [ -n "$vardas" ]; do
  echo "Perskaityta: $vardas"
done < "$failas"
```

---

## Darbo eiga

1. Komandą **išbandyk terminale** (Mac: pirma parašyk `bash`).
2. Perkelk ją į skriptą.
3. `chmod +x` → `bash -n` → paleisk.
4. Testuok: `bash tests/tikrinti.sh N`.
5. Kai viskas žalia: `git add` → `git commit -m "..."` → `git push`.
