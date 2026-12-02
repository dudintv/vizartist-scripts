## BG takes size from "this" container and change size of another container with calculation

#### Version 1.16.0 (2 December 2026)

* fix: respect min size with zero sizes
* fix: don't hide bg with the corresponding checkbox is off

#### Version 1.15.0 (7 Oktober 2026)

* feature: "progress" as a controller for animations

#### Version 1.14.0 (7 June 2023)
* feature: "off-size" with transition between static "off" size and dynamic "on"

#### Version 1.13.0 (1 June 2023)
* add margin for min-container sizes by X and Y axis

#### Version 1.12.0 (11 May 2023)
* add an additional "Get size from" mode as "Child by index + subpath" to make possible get exact source container by schema "path + index + path"
* fix coordinates for autofollow positions

#### Version 1.11.1 (5 May 2023)
* improve working with inertia
* add a workaround to fix the vizrt issue when the new object has wrong bounding box right after it's loaded
* fix: target path with ".." (level up in hierarchy) 

#### Version 1.11.0 (23 April 2023)
* add comprehensive source container selector

#### Version 1.10.0 (21 April 2023)
* add dynamic alignment by X and Y axis

#### Version 1.9.1 (21 April 2023)
* refactor variables names to camelCase
* small UI fixes

#### Version 1.9.0 (21 April 2023)
* add sizing-pause functionality

#### Version 1.8.1 (20 April 2023)
* fix "random floating" effect when the bg changes size and position at the same time

#### Version 1.8 (17 February 2021)
* translated to English
* add autofollow by X
* add inertion animation by X

#### Version 1.7 (22.09.2020)
* add Z axis

#### Версия 1.6 (07 сентября 2015)
* теперь скрипт меняет не только Scaling, но и Geometry. Что удобно для работы с Rectagle и Noggi

#### Версия 1.5 (20 июля 2015)
* теперь синхронизируется позиция по Y-оси

### Версия 1.4.1 (14 мая 2013)
* добавил учет минимального размера по X,Y,XY по контейнеру

#### Версия 1.4 (14 августа 2012)
* добавил режим "Один из потомков"

#### Версия 1.3 (15 августа 2011)
* теперь можно без последствий анимировать родительские контейнеры по масштабу, т.е. теперь габариты работают через глобальные размеры

#### Версия 1.2 (10 августа 2011)
* исправил нерабочий режим "Максимальный из потомков"
