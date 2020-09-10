The chess engine Deuterium starts with a piece values set at 0. Can the optimizer improve the initial values? Let's see the results after 1000 trials. Pawn values should be close to 100, knight values close to 300, bishop values close to 300, rook values close to 500 and queen values close to 1000.

## Tuning

```c++
python tuner.py --engine ./engines/deuterium/deuterium.exe --opening-file ./start_opening/ogpt_chess_startpos.epd --concurrency 6 --games-per-trial 12 --base-time-sec 2
trials: 1000, games_per_trial: 12

[I 2020-09-10 17:59:56,590] A new study created in RDB with name: piece_value
Warning, best param from previous trial is not found!, Use the init param.
init param: {'PawnValueOp': 0, 'PawnValueEn': 0, 'KnightValueOp': 0, 'KnightValueEn': 0, 'BishopValueOp': 0, 'BishopValueEn': 0, 'RookValueOp': 0, 'RookValueEn': 0, 'QueenValueOp': 0, 'QueenValueEn': 0}
Warning, init value is not found!
init best value: 0.5
starting trial: 0 ...
suggested param: {'PawnValueOp': 466, 'PawnValueEn': 381, 'KnightValueOp': 175, 'KnightValueEn': 512, 'BishopValueOp': 36, 'BishopValueEn': 431, 'RookValueOp': 277, 'RookValueEn': 677, 'QueenValueOp': 383, 'QueenValueEn': 1995}
init param: {'PawnValueOp': 0, 'PawnValueEn': 0, 'KnightValueOp': 0, 'KnightValueEn': 0, 'BishopValueOp': 0, 'BishopValueEn': 0, 'RookValueOp': 0, 'RookValueEn': 0, 'QueenValueOp': 0, 'QueenValueEn': 0}
init value: 0.5
[I 2020-09-10 18:00:07,516] Trial 0 finished with value: 0.5005 and parameters: {'PawnValueOp': 466, 'PawnValueEn': 381, 'KnightValueOp': 175, 'KnightValueEn': 512, 'BishopValueOp': 36, 'BishopValueEn': 431, 'RookValueOp': 277, 'RookValueEn': 677, 'QueenValueOp': 383, 'QueenValueEn': 1995}. Best is trial 0 with value: 0.5005.
starting trial: 1 ...
suggested param: {'PawnValueOp': 750, 'PawnValueEn': 403, 'KnightValueOp': 106, 'KnightValueEn': 306, 'BishopValueOp': 418, 'BishopValueEn': 129, 'RookValueOp': 112, 'RookValueEn': 681, 'QueenValueOp': 1840, 'QueenValueEn': 586}
best param: {'PawnValueOp': 466, 'PawnValueEn': 381, 'KnightValueOp': 175, 'KnightValueEn': 512, 'BishopValueOp': 36, 'BishopValueEn': 431, 'RookValueOp': 277, 'RookValueEn': 677, 'QueenValueOp': 383, 'QueenValueEn': 1995}
best value: 0.5005
[I 2020-09-10 18:00:23,233] Trial 1 finished with value: 0.0 and parameters: {'PawnValueOp': 750, 'PawnValueEn': 403, 'KnightValueOp': 106, 'KnightValueEn': 306, 'BishopValueOp': 418, 'BishopValueEn': 129, 'RookValueOp': 112, 'RookValueEn': 681, 'QueenValueOp': 1840, 'QueenValueEn': 586}. Best is trial 0 with value: 0.5005.
starting trial: 2 ...
suggested param: {'PawnValueOp': 155, 'PawnValueEn': 97, 'KnightValueOp': 10, 'KnightValueEn': 644, 'BishopValueOp': 934, 'BishopValueEn': 916, 'RookValueOp': 299, 'RookValueEn': 44, 'QueenValueOp': 745, 'QueenValueEn': 955}
best param: {'PawnValueOp': 466, 'PawnValueEn': 381, 'KnightValueOp': 175, 'KnightValueEn': 512, 'BishopValueOp': 36, 'BishopValueEn': 431, 'RookValueOp': 277, 'RookValueEn': 677, 'QueenValueOp': 383, 'QueenValueEn': 1995}
best value: 0.5005

...

[I 2020-09-10 18:01:41,567] Trial 5 finished with value: 0.5018329999999999 and parameters: {'PawnValueOp': 120, 'PawnValueEn': 395, 'KnightValueOp': 279, 'KnightValueEn': 657, 'BishopValueOp': 427, 'BishopValueEn': 608, 'RookValueOp': 886, 'RookValueEn': 759, 'QueenValueOp': 906, 'QueenValueEn': 1934}. Best is trial 5 with value: 0.5018329999999999.
starting trial: 6 ...
suggested param: {'PawnValueOp': 5, 'PawnValueEn': 31, 'KnightValueOp': 876, 'KnightValueEn': 122, 'BishopValueOp': 812, 'BishopValueEn': 34, 'RookValueOp': 204, 'RookValueEn': 17, 'QueenValueOp': 258, 'QueenValueEn': 546}
best param: {'PawnValueOp': 120, 'PawnValueEn': 395, 'KnightValueOp': 279, 'KnightValueEn': 657, 'BishopValueOp': 427, 'BishopValueEn': 608, 'RookValueOp': 886, 'RookValueEn': 759, 'QueenValueOp': 906, 'QueenValueEn': 1934}
best value: 0.5018329999999999

...

[I 2020-09-10 23:32:32,987] Trial 979 finished with value: 0.5156690000000016 and parameters: {'PawnValueOp': 56, 'PawnValueEn': 83, 'KnightValueOp': 155, 'KnightValueEn': 101, 'BishopValueOp': 124, 'BishopValueEn': 175, 'RookValueOp': 471, 'RookValueEn': 240, 'QueenValueOp': 962, 'QueenValueEn': 1860}. Best is trial 979 with value: 0.5156690000000016.

...

suggested param: {'PawnValueOp': 18, 'PawnValueEn': 124, 'KnightValueOp': 93, 'KnightValueEn': 157, 'BishopValueOp': 88, 'BishopValueEn': 94, 'RookValueOp': 497, 'RookValueEn': 252, 'QueenValueOp': 898, 'QueenValueEn': 1936}
best param: {'PawnValueOp': 56, 'PawnValueEn': 83, 'KnightValueOp': 155, 'KnightValueEn': 101, 'BishopValueOp': 124, 'BishopValueEn': 175, 'RookValueOp': 471, 'RookValueEn': 240, 'QueenValueOp': 962, 'QueenValueEn': 1860}
best value: 0.5156690000000016
[I 2020-09-10 23:39:26,920] Trial 999 finished with value: 0.125 and parameters: {'PawnValueOp': 18, 'PawnValueEn': 124, 'KnightValueOp': 93, 'KnightValueEn': 157, 'BishopValueOp': 88, 'BishopValueEn': 94, 'RookValueOp': 497, 'RookValueEn': 252, 'QueenValueOp': 898, 'QueenValueEn': 1936}. Best is trial 979 with value: 0.5156690000000016.

```

After 1000 trials it comes up with:
```
best param: {'PawnValueOp': 56, 'PawnValueEn': 83, 'KnightValueOp': 155, 'KnightValueEn': 101, 'BishopValueOp': 124, 'BishopValueEn': 175, 'RookValueOp': 471, 'RookValueEn': 240, 'QueenValueOp': 962, 'QueenValueEn': 1860}
```

from the init param of:
```
init param: {'PawnValueOp': 0, 'PawnValueEn': 0, 'KnightValueOp': 0, 'KnightValueEn': 0, 'BishopValueOp': 0, 'BishopValueEn': 0, 'RookValueOp': 0, 'RookValueEn': 0, 'QueenValueOp': 0, 'QueenValueEn': 0}
```

## Game match
One engine will use the init value and the other engine will use the value from best param. Time control is 15s base time + 100ms increment/move.

```c++
Score of deuterium_best_param vs deuterium_init: 20 - 0 - 0  [1.000] 20
...      deuterium_best_param playing White: 10 - 0 - 0  [1.000] 10
...      deuterium_best_param playing Black: 10 - 0 - 0  [1.000] 10
...      White vs Black: 10 - 10 - 0  [0.500] 20
Elo difference: inf +/- nan, LOS: 100.0 %, DrawRatio: 0.0 %
Finished match
```
The best param won all its games.

