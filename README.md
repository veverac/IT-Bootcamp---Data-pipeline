### ETL projekt - Da li pobede prodaju dresove?

Projekat obrađuje podatke prodavnice Northern Star Shop i fudbalske lige NSL

## Opis projekta

Cilj projekta je da povežem podatke o prodaji proizvoda sa podacima o fudbalskim timovima i njihovim rezultatima.

Podaci su preuzimani sa API-ja, kao i iz CSV i parquet fajlova.

Prvo su napravljene funkcije za preuzimanje svih potrebnih podataka, koje čuvaju originalne fajlove u /data/raw folderu.

Nakon toga, napisane su funkcije za čišćenje preuzetih podataka:

- uklonjeni su duplikati;
- sređeni tekstualni podaci;
- uređene cene;
- izvršena validacija porudžbina

## Obrada i analiza podataka

Nakon čišćenja, podaci o porudžbinama povezani su sa proizvodima i fudbalskim klubovima.

Na osnovu rezultata odigranih utakmica formirana je tabela lige, a zatim su analizirani prihodi ostvareni na dan utakmice i tokom naredna tri dana.

Izračunati su ukupni prihodi po klubovima i kategorijama proizvoda, kao i prosečni dnevni prihodi u zavisnosti od rezultata utakmice.

Obrađeni podaci i izveštaji čuvaju se u direktorijumu data/processed/, u CSV i Parquet formatima.

## Rezultati

Tokom obrade dobijeni su sledeći rezultati:
Tokom obrade dobijeni su sledeći rezultati:

| Pokazatelj | Vrednost |
|---|---:|
| Ukupan broj porudžbina | 1.852 |
| Duplikati | 12 |
| Ispravne porudžbine | 1.800 |
| Odbijene porudžbine | 52 |
| Ukupan prihod | 10.045.400 |

### Prodaja u zavisnosti od rezultata utakmica

| Rezultat utakmice | Prosečan dnevni prihod |
|---|---:|
| Pobeda (W) | 8.847,29 |
| Nerešeno (D) | 5.176,23 |
| Bez rezultata (none) | 4.640,62 |
| Poraz (L) | 2.986,22 |

Analiza pokazuje da je prosečan dnevni prihod nakon pobede približno **2,96 puta veći** nego nakon poraza.

Ovo ukazuje na povezanost rezultata utakmica i prodaje klupskih proizvoda, ali ne dokazuje direktnu uzročno-posledičnu vezu.

### Grafički prikaz rezultata

![Prosečan dnevni prihod prema rezultatu utakmice](data/processed/sales_after_results.png)

## Dodatne funkcionalnosti

Pored osnovnog ETL procesa, napravljene su i funkcije za:

- Beleženje koraka izvršavanja u `pipeline.log`.
- Grafički prikaz prosečnih dnevnih prihoda pomoću biblioteke Matplotlib.
- Izdvajanje kupaca sa najvećom ukupnom potrošnjom.
