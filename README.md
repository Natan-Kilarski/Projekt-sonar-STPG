# Dobór elementów sonaru:
## 1. Ultradźwiękowy czujnik odległości:
| Model | Cena (botland) | Zakres pomiarowy | Kąt pomiarowy | Napięcie zasilania | Pobór prądu | Wymiary |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| HY-SRF05 | 9,90 zł | 2-400/2-450 cm | +/- 15° | 4,5-5 VDC | 15 mA | 45 x 20 x 15 mm |
| WPSE306N | 27,90 zł | 3-550 cm | 15 | 3,3-5 VDC | 50-100 mA | 49 x 22 x 19 mm |
| HC-SR04 | 8,90 zł | 2-200/2-400 cm? | <15° | 5 VDC | 15 mA | 45 x 20 x 15 mm |

### Wartości wspólne:
- częstotliwość ultradźwięków - 40 kHz
- długość impulsu wyzwalającego - 10 us
- możliwość zasilania napięciem 5 V
- liczba wymaganych pinów cyfrowych - 2
  
### Napięcia stanów logicznych:
- HY-SRF05 - output high 5 VDC, output low 0 VDC, brak informacji odnośnie stanów logicznych wejścia
- WPSE306N - brak informacji
- HC-SR04 - TRIG - high 5 V, ECHO - high 5 V, stany low - brak informacji
- rozdzielczość deklarowana - ok. 3 mm

### Ostateczny wybór - HY-SRF05

## 2. Czujnik temperatury i wilgotności względnej:
| Model | Zakres pomiaru temperatury, [°C] | Typowa dokładność pomiaru temperatury, [°C] | Rozdzielczość pomiaru temperatury, [°C] | Rodzaj komunikacji | Liczba pinów sygnałowych | Typowy pobór prądu podczas pomiaru, [mA] | Maksymalny pobór prądu podczas pomiaru, [mA] |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| DKT11 | 0 - 50 | ±2 | 1 | Jednoprzewodowa | 1 | 0,5 | 2,5 |
| DHT22 | -40 - 80 | ±0,5 | 0,1 | Jednoprzewodowa |1 | Nieustalony | 2,5 |
| Grove AHT20 | -40 - 85 | ±0,3 | 0,01 | I2C | 2 | 0,98* | Nieustalony |
| Adafruit AHT20 | -40 - 85 | ±0,3 | 0,01 | I2C | 2 | 0,98* | Nieustalony |

##### *wartość dotycząca samego czujnika AHT20, a nie całego modułu

| Model | Zakres pomiaru wilgotności, [%RH] | Typowa dokładność pomiaru wilgotności, [%RH] | Rozdzielczość pomiaru wilgotności, [%RH] | Wymiary, [mm] | Cena, [zł] |
| :---: | :---: | :---: | :---: | :---: | :---: |
| DKT11 | 20 - 80 / 20 - 90 | ±5 | 1 | 15,5x12x5,5 | 11,10 |
| DHT22 | 0 - 100 | ±2 | 0,1 | 25x15,1x7,7 | 29,90 |
| Grove AHT20 | 0 - 100 | ±2 | 0,024 | 24x20x12 | 21,90 |
| Adafruit AHT20 | 0 - 100 | ±2 | 0,024 | 25,4x17,8x5 | 26,90 |

- wszystkie wymienione wyżej czujniki mają możliwość zasilania napięciem 5V
- złącze Grove wymaga odpowiedniego przewodu lub przejściówki do podłączenia do Arduino Uno R3, złącze goldpin używane przy stosowaniu modułu Adafruit umoliwia wykorzystanie standardowych przewodów
  
### Ostateczny wybór - Adafruit AHT20

## 3. Silnik:
### Rozważano wybór silnika prądu stałego, silnika krokowego oraz serwomechanizmu pozycyjnego. Wybór padł na serwomechanizm, ponieważ ma wbudowany sterownik, jego wymiary są niewielkie, a zadawanie kąta jest proste. Założono, że obracany będzie wyłącznie ultradźwiękowy czujnik odległości, a płytka Arduino z czujnikiem temperatury i wilgotności pozostanie nieruchoma.

| Model | Typ | Deklarowany zakres obrotu, [°] | Materiał przekładni | Napięcie zasilania, [V] | Stall torque przy zasilaniu 4,8 V, [kgf·cm] | Stall torque przy zasilaniu 6 V, [kgf·cm] |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| SG-90 Micro 180° | Micro | 180 | Tworzywo sztuczne | 4,8 - 6 | 1,8 | Nieustalony |
| MG90S Micro | Micro | Zależny od wersji, dostępny 180 | Metal | 4,8 - 6 | 1,8 | 2,2 |
| PowerHD HD-1160A | Medium | ok. 165 | Tworzywo sztuczne | 4,8 - 6 | 2 | 2,7 |
| TowerPro SG90 180° | Micro | 180 | Tworzywo sztuczne | 4 - 6 | ok. 1,8 | Nieustalony |

| Model | Wymiary, [mm] | Powolność obrotu przy zasilaniu 4,8 V, [s/60°] | Powolność obrotu przy zasilaniu 6 V, [s/60°] | Cena, [zł] |
| :---: | :---: | :---: | :---: | :---: |
| SG-90 Micro 180° | 22x11,5x27 | 0,1 | Nieustalona | 12,90 |
| MG90S Micro | 22,8x12,2x28,5 | 0,1 | 0,08 | 22,90 |
| PowerHD HD-1160A | 29x12x30,2 / 28x13,2x29,6 | 0,12 | 0,11 | 22,90 |
| TowerPro SG90 180° | 22x11,5x27 | ok/ 0,1 | Nieustalona | 44,90 |

- w przypadku serewomechanizmów nie udało się znaleźć wiarygodnych danych dotyczących maksymalnego prądu; założono jednak, że przy budowie sonaru silnik będzie zasilany zewnętrznym silnikiem, a nie płytką Arduino - proponowany zasilacz: Akyga 5 V / 2 A - DC

### Ostateczny wybór - SG-90 micro 180°
