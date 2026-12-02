# Uruchomienie RoboRacera

## 1. Terminal 1 – uruchomienie symulacji

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch roboracer_sim simulation.launch.py
```

## 2. Terminal 2 – uruchomienie rejestratora trajektorii

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
python3 src/roboracer_sim/scripts/trajectory_recorder.py
```

## 3. Terminal 3 – uruchomienie sterowania hybrydowego (kamera + LiDAR)

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
python3 src/roboracer_sim/scripts/hybrid_line_lidar_follower.py
```

## 4. Zakończenie przejazdu

1. W terminalu 3 naciśnij `Ctrl+C`, aby zatrzymać sterowanie.
2. Odczekaj około 3 sekundy, aż rejestrator zakończy zapis.
3. W terminalu 1 naciśnij `Ctrl+C`, aby wyłączyć symulację.

## 5. Lokalizacja zapisanego CSV

```text
/home/developer/ros2_ws/src/roboracer_sim/config/trajectory_actual.csv
```

## 6. Porównanie trajektorii

W pliku `compare_trajectories.py` należy ustawić dwie ścieżki:

- `IDEAL_CSV` – idealna trajektoria środka toru.
- `ACTUAL_CSV` – rzeczywista trajektoria samochodu.

Uruchomienie:

```bash
cd ~/ros2_ws
python3 src/roboracer_sim/scripts/compare_trajectories.py
```

Wyniki zostaną zapisane w:

```text
/home/developer/ros2_ws/src/roboracer_sim/config/trajectory_comparison/
```

Program generuje wykresy trajektorii, błędu poprzecznego i histogram błędów oraz pliki CSV ze szczegółowymi wynikami i statystykami.