### Install on virtual environment on Windows 10
* Install python 3.8 or later.  
  * Link: https://www.python.org/downloads/
* Create game_param_tuner folder on your c or other drive. I will use my d drive. Use your windows explorer to create a folder. It would look like this.  
  `d:\game_param_tuner`
* Download this <a href="https://github.com/fsmosca/Optuna-Game-Parameter-Tuner" target="_blank">repo</a>, see at the top right.  
  * Code->Download ZIP
* Put the downloaded file `Optuna-Game-Parameter-Tuner-master.zip` into the `game_param_tuner` folder.  
* Run powershell as administrator.  
  * In the search box at lower left of window, type `powershell` and select `Run as administrator`. You should see this.  
  `PS C:\WINDOWS\system32>`  
* Change to `game_param_tuner` folder.  
  `PS C:\WINDOWS\system32> cd d:\game_param_tuner`  
* Check the contents of the current folder by typing dir.   
  `PS D:\game_param_tuner> dir`  
  You should see this.  
```
      Directory: D:\game_param_tuner


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        12/10/2020  11:30 pm       16287737 Optuna-Game-Parameter-Tuner-master.zip
```
* Unzip the file  
  `PS D:\game_param_tuner> Expand-Archive Optuna-Game-Parameter-Tuner-master.zip .\`  
* Type dir to see the folder `Optuna-Game-Parameter-Tuner-master`  
  `PS D:\game_param_tuner> dir`  
  You should see this.  
```
      Directory: D:\game_param_tuner


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        13/10/2020   2:05 pm                Optuna-Game-Parameter-Tuner-master
-a----        12/10/2020  11:30 pm       16287737 Optuna-Game-Parameter-Tuner-master.zip
```
* Change to folder `Optuna-Game-Parameter-Tuner-master`.  
  `PS D:\game_param_tuner> cd Optuna-Game-Parameter-Tuner-master`  
* See the contents of current folder.  
  `PS D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master> dir`  
  You should see this.  
```
      Directory: D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        13/10/2020   2:21 pm                engines
d-----        13/10/2020   2:21 pm                start_opening
d-----        13/10/2020   2:21 pm                tools
d-----        13/10/2020   2:21 pm                tourney_manager
d-----        13/10/2020   2:21 pm                visuals
-a----        12/10/2020   5:33 am           1865 .gitignore
-a----        12/10/2020   5:33 am           1064 LICENSE
-a----        12/10/2020   5:33 am          11202 README.md
-a----        12/10/2020   5:33 am            636 requirements.txt
-a----        12/10/2020   5:33 am          32886 tuner.py
```

* Check the version of your installed python.  
  `PS D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master> python --version`  
  This is what I have.  
  `Python 3.8.5`  
  
* Create virtual environment on myvenv.  
  `PS D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master> python -m venv myvenv`  
  
* Type dir and notice the folder myvenv.  
  `PS D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master> dir`  
```
    Directory: D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        13/10/2020   2:21 pm                engines
d-----        13/10/2020   2:33 pm                myvenv
d-----        13/10/2020   2:21 pm                start_opening
d-----        13/10/2020   2:21 pm                tools
d-----        13/10/2020   2:21 pm                tourney_manager
d-----        13/10/2020   2:21 pm                visuals
-a----        12/10/2020   5:33 am           1865 .gitignore
-a----        12/10/2020   5:33 am           1064 LICENSE
-a----        12/10/2020   5:33 am          11202 README.md
-a----        12/10/2020   5:33 am            636 requirements.txt
-a----        12/10/2020   5:33 am          32886 tuner.py
```
  
* Activate the virtual environment.  
  * Modify the restriction first.  
    `PS D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master> Set-ExecutionPolicy unrestricted`  
    Then type A  
  * Activate it.  
  `PS D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master> .\myvenv\scripts\activate`  
  The prompt changes and would look like this.  
  `(myvenv) PS D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master>`
  
* Install the requirements.  
  `(myvenv) PS D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master> pip install -r requirements.txt`  
  Wait for it to finish.  
  `(myvenv) PS D:\game_param_tuner\Optuna-Game-Parameter-Tuner-master>`
  
This setup is done. You can now optimize a param of an engine. Lets try to optimize 2 search param of Stockfish. The `FutMargin` and `RazorMargin`. 