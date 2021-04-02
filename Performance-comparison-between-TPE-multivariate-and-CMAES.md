## A. Setup
The goal is to find which sampler is better [tpe multivariate](https://medium.com/optuna/multivariate-tpe-makes-optuna-even-more-powerful-63c4bfbaebe2) or [cmaes](https://medium.com/optuna/introduction-to-cma-es-sampler-ee68194c8f88), when the objective is to find the best values of knights and rooks using Deuterium engine. The objective value is calculated from the result of engine vs engine match at 200 games with a time control of 2s+50ms. This study has 100 trials, once the two studies are completed the resulting optimized parameter values from both samplers will be tested against the default parameter values of Deuterium.

#### Default knight and rook values of Deuterium
```
KnightValueOp = 325
KnightValueEn = 315
RookValueOp = 493
RookValueEn = 525
```
Op stands for Opening while En stands for Ending.

The calculation of performance as verification of the optimized parameter values will be done by a round-robin tournament among the default, tpe multivariate and that of cmaes. Each pair will be a match of 2000 games at a time control of 10s+50ms.

Optuna version that will be used in this optimization is 2.6.0.

## B. Parameters to be optimized
Rook values are close to 500, in RookValueEn the max is 700, this is a test of how the samplers would handle such a wider range since both are limited to only 100 trials.
```
--input-param "{'KnightValueOp': {'default':225, 'min':200, 'max':400, 'step':1}, 'KnightValueEn': {'default':215, 'min':200, 'max':400, 'step':1}, 'RookValueOp': {'default':400, 'min':300, 'max':600, 'step':1}, 'RookValueEn': {'default':625, 'min':400, 'max':700, 'step':1}}"
```

## C. The initial best value
This optimization requires that the best parameter values has to beat the old best parameter values by more than 55%.  
`--initial-best-value=0.55`  
That means in a match of 200 games the best parameter should score more than 110 points. This high margin of winning increases the  probability that the parameter output after the optimization is truly the best.

## D. Command line
### tpe multivariate batch file
```
set study_name=tpe_multivariate
set engine_file=./engines/deuterium/deuterium.exe
set threshold_pruner_result=0.35

python tuner.py --study-name %study_name% --sampler name=tpe multivariate=true ^
--initial-best-value=0.55 ^
--engine %engine_file% --common-param "{'Hash': 128}" ^
--concurrency 6 --opening-file ./start_opening/ogpt_chess_startpos.epd --opening-format epd ^
--input-param "{'KnightValueOp': {'default':225, 'min':200, 'max':400, 'step':1}, 'KnightValueEn': {'default':215, 'min':200, 'max':400, 'step':1}, 'RookValueOp': {'default':400, 'min':300, 'max':600, 'step':1}, 'RookValueEn': {'default':625, 'min':400, 'max':700, 'step':1}}" ^
--games-per-trial 200 --trials 100 ^
--base-time-sec 2 --inc-time-sec 0.05 ^
--pgn-output %study_name%.pgn ^
--threshold-pruner result=%threshold_pruner_result%
```

### cmaes batch file
```
set study_name=cmaes
set engine_file=./engines/deuterium/deuterium.exe
set threshold_pruner_result=0.35

python tuner.py --study-name %study_name% --sampler name=cmaes ^
--initial-best-value=0.55 ^
--engine %engine_file% --common-param "{'Hash': 128}" ^
--concurrency 6 --opening-file ./start_opening/ogpt_chess_startpos.epd --opening-format epd ^
--input-param "{'KnightValueOp': {'default':225, 'min':200, 'max':400, 'step':1}, 'KnightValueEn': {'default':215, 'min':200, 'max':400, 'step':1}, 'RookValueOp': {'default':400, 'min':300, 'max':600, 'step':1}, 'RookValueEn': {'default':625, 'min':400, 'max':700, 'step':1}}" ^
--games-per-trial 200 --trials 100 ^
--base-time-sec 2 --inc-time-sec 0.05 ^
--pgn-output %study_name%.pgn ^
--threshold-pruner result=%threshold_pruner_result%
```

## E. Optimization Results

### tpe multivariate best parameters
The best trial found was at 88, that means succeeding trials such as 89 to 100 could not beat trial 88 by more than 55% score from engine vs engine match.
```
study best param: {'KnightValueEn': 293, 'KnightValueOp': 329, 'RookValueEn': 526, 'RookValueOp': 543}
study best value: 0.5511718750000001
study best trial number: 88
```

### cmaes best parameters
```
study best param: {'KnightValueEn': 337, 'KnightValueOp': 329, 'RookValueEn': 508, 'RookValueOp': 496}
study best value: 0.5511718750000001
study best trial number: 7
```

## F. Game verification
Total games to be played is 6000. This is the round-robin results so far, default as reference is set at rating 0.0.
```
Summary:

   # PLAYER             :  RATING  POINTS  PLAYED   (%)
   1 cmaes              :    20.8    72.0     138    52
   2 tpemultivariate    :    10.5    69.0     138    50
   3 default            :     0.0    65.0     136    48
```

```
Head to head statistics:

1) cmaes           20.8 :    138 (+34,=76,-28),  52.2 %

   vs.                    :  games (  +,  =,  -),   (%) :    Diff
   tpemultivariate        :     70 ( 17, 39, 14),  52.1 :   +10.2
   default                :     68 ( 17, 37, 14),  52.2 :   +20.8

2) tpemultivariate 10.5 :    138 (+30,=78,-30),  50.0 %

   vs.                    :  games (  +,  =,  -),   (%) :    Diff
   cmaes                  :     70 ( 14, 39, 17),  47.9 :   -10.2
   default                :     68 ( 16, 39, 13),  52.2 :   +10.5

3) default          0.0 :    136 (+27,=76,-33),  47.8 %

   vs.                    :  games (  +,  =,  -),   (%) :    Diff
   cmaes                  :     68 ( 14, 37, 17),  47.8 :   -20.8
   tpemultivariate        :     68 ( 13, 39, 16),  47.8 :   -10.5
```

