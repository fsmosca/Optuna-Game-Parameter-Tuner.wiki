## Description
Parameters to be optimized:
```python
PawnValueEn', {'default': 92, 'min': 84, 'max': 120, 'step': 2},  
BishopValueOp', {'default': 350, 'min': 300, 'max': 360, 'step': 3},
BishopValueEn', {'default': 350, 'min': 300, 'max': 360, 'step': 3},
RookValueEn', {'default': 525, 'min': 490, 'max': 550, 'step': 5},
QueenValueOp', {'default': 985, 'min': 975, 'max': 1050, 'step': 5}
```
The default values are Deuterium's default and considered to be the best. The base engine will start from these values and the test engine will take the suggested values from optuna optimizer.

## Command line
```
python tuner.py --engine ./engines/deuterium/deuterium.exe --opening-file ./start_opening/ogpt_chess_startpos.epd --concurrency 6 --games-per-trial 32 --base-time-sec 2 --inc-time-sec 0.10 --trials 1000 --study-name piece_value2
```

## Tuning
```python
trials: 1000, games_per_trial: 32
input param: OrderedDict([('PawnValueEn', {'default': 92, 'min': 84, 'max': 120, 'step': 2}), ('BishopValueOp', {'default': 350, 'min': 300, 'max': 360, 'step': 3}), ('BishopValueEn', {'default': 350, 'min': 300, 'max': 360, 'step': 3}), ('RookValueEn', {'default': 525, 'min': 490, 'max': 550, 'step': 5}), ('QueenValueOp', {'default': 985, 'min': 975, 'max': 1050, 'step': 5})])

[I 2020-09-11 18:58:13,590] A new study created in RDB with name: piece_value2
Warning, best param from previous trial is not found!, use an init param based from input param.
init best param: {'PawnValueEn': 92, 'BishopValueOp': 350, 'BishopValueEn': 350, 'RookValueEn': 525, 'QueenValueOp': 985}
Warning, init value is not found!, use init best value 0.5.
init best value: 0.5

starting trial: 0 ...
suggested param: {'PawnValueEn': 108, 'BishopValueOp': 333, 'BishopValueEn': 318, 'RookValueEn': 520, 'QueenValueOp': 1015}
init param: {'PawnValueEn': 92, 'BishopValueOp': 350, 'BishopValueEn': 350, 'RookValueEn': 525, 'QueenValueOp': 985}
init value: 0.5
[I 2020-09-11 18:59:40,201] Trial 0 finished with value: 0.503171875 and parameters: {'PawnValueEn': 108, 'BishopValueOp': 333, 'BishopValueEn': 318, 'RookValueEn': 520, 'QueenValueOp': 1015}. Best is trial 0 with value: 0.503171875.
starting trial: 1 ...
suggested param: {'PawnValueEn': 112, 'BishopValueOp': 315, 'BishopValueEn': 351, 'RookValueEn': 545, 'QueenValueOp': 1000}
best param: {'PawnValueEn': 108, 'BishopValueOp': 333, 'BishopValueEn': 318, 'RookValueEn': 520, 'QueenValueOp': 1015}
best value: 0.503171875

...

[I 2020-09-11 20:15:55,694] Trial 49 finished with value: 0.438 and parameters: {'PawnValueEn': 114, 'BishopValueOp': 348, 'BishopValueEn': 306, 'RookValueEn': 550, 'QueenValueOp': 1035}. Best is trial 47 with value: 0.5173437499999999.

best param: {'BishopValueEn': 306, 'BishopValueOp': 357, 'PawnValueEn': 114, 'QueenValueOp': 1040, 'RookValueEn': 550}
best value: 0.5173437499999999
best trial number: 47

...

[I 2020-09-12 05:20:00,596] Trial 250 finished with value: 0.5 and parameters: {'PawnValueEn': 110, 'BishopValueOp': 342, 'BishopValueEn': 348, 'RookValueEn': 490, 'QueenValueOp': 990}. Best is trial 249 with value: 0.5877812499999995.

best param: {'BishopValueEn': 348, 'BishopValueOp': 342, 'PawnValueEn': 108, 'QueenValueOp': 990, 'RookValueEn': 490}
best value: 0.5877812499999995
best trial number: 249

...
```

## Game test
The best parameters after 250 trials are used by deuterium_optuna_250_trials. It won against the default after 100 games at time control of 5s base time + 100ms inc/move.

```
Score of deuterium_optuna_250_trials vs deuterium_default: 34 - 19 - 47  [0.575] 100
...      deuterium_optuna_250_trials playing White: 22 - 6 - 22  [0.660] 50
...      deuterium_optuna_250_trials playing Black: 12 - 13 - 25  [0.490] 50
...      White vs Black: 35 - 18 - 47  [0.585] 100
Elo difference: 52.5 +/- 49.9, LOS: 98.0 %, DrawRatio: 47.0 %
Finished match
```

## Plots after 10 trials
![Importance](https://i.imgur.com/ca1BIqg.png)

***

![Coordinate](https://i.imgur.com/zr1O5fR.png)

***

![Contour](https://i.imgur.com/OphtEu6.png)

***

## Plots after 50 trials
![Importance50](https://i.imgur.com/UVLD832.png)

***

![Contour50](https://i.imgur.com/F0bog7s.png)

***

![Contour50_1](https://i.imgur.com/x75Umn3.png)

***

## Plots after 250 trials

![opt_hist_250](https://i.imgur.com/DhwEFR3.png)

***

![importance_250](https://i.imgur.com/2lhLw9Y.png)

***

![slice_250](https://i.imgur.com/wM2C3Aa.png)

***

![coordinate_250](https://i.imgur.com/8DsiX51.png)

***

![contour_250](https://i.imgur.com/gocnqXx.png)

***

![contour1_250](https://i.imgur.com/oEIFok9.png)

