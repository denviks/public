# Что важно знать
- Blueprint привязан к твоему remote.rf_bridge_433_sonoff_100085345d.
- Для распознавания кнопки используется её точное название в событии sonoff.remote.
- При переименовании RF-кнопки потребуется обновить название в соответствующей автоматизации.
- Для запуска другой автоматизации выбран вариант с соблюдением её условий (skip_condition: false)

## Что бы смотреть что слышит HA , нужно:
-
- https://ha.ordinateur.ru/config/tools/event
- Evenements
- Écouter les événements
- Evenement auquel s'abonner ```sonoff.remote```
- Commencer a ecouter
  ```
  command: 14
  name: Белый пульт Левая кнопка
  ```
 
