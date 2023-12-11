# Report

## 20.09-04.10 

Запланировано:
* Найти набор данных с размеченной грудной клеткой
* Изучить U-net и сделать ревью
* Изучить Pytorch Lightning - потестить модель(MNIST)
* Обзор литературы по методам сегментации

Удалось реализовать:
* Найден набор данных [Dataset](https://www.evernote.com/shard/s715/sh/05847b1a-10bf-fbca-7712-c542e2f100e9/kTFh6g6MxyifS87Cd2bOKtgHfzGwYjtKJMyB1asJ0FXjFsiI_LolP_h77Q)
* Изучена Unet-архитектура и составлено ревью [U-Net Review](https://www.evernote.com/shard/s715/sh/31ccaa16-d91d-b4dd-b286-6626f692ef60/tzKwGOFtDsXpcTj-apfBpqO2Qzf2KR9qwYB_fnuQsc8aDnslHXKudbb_rg)
* Протестировал Pytorch Lightning [Repo](https://github.com/AdelChernyatov/Course_work/blob/homework/Pytorch_ligthing.ipynb)
* [Обзор литературы](https://www.evernote.com/shard/s715/sh/38b945ad-c5bb-3cab-2ebf-2e1872afe228/vJhRAEH8ahZdebIipB2pF9l8ctgd64fASMRRH1wJBOA6jdwgvhEzJK-PSA)

## 04.10 - 25.10
Запланирована работа с данными:
* Изучение
* Фильтрация
* Построение масок
* Обработка
* Создание DataModule
 

Реализовано:
* Отображение сегментации на рентгеновском снимке
* Избавление от неподходящих снимков
* Реализация построение масок по аннотациям( json файл )
* Реализация UnetDataModule

[commit](https://github.com/AdelChernyatov/Course_work/blob/homework/Data_processing.ipynb)

## 25.10 - 09.11

Запланировано:
* Построение архитектуры U-Net
* Тренировка модели
* Тестирование модели

Реализовано:
* Построение архитектуры U-Net
* Тренировка модели(не до конца)

[commit](https://github.com/AdelChernyatov/Course_work/blob/homework/U-Net.ipynb)

## 09.11 - 14.11

Запланировано:
* Тренировка модели
* Тестирование модели

Реализовано:
* Тренировка модели
* Тестирование модели

[commit](https://github.com/AdelChernyatov/Course_work/commit/c46cc2ac50d03d21a070a6725142f03d1edf1a3e)


## 14.11 - 29.11

Запланировано:
* Вычислить коэф. Дайса.
* Визуализировать плохо предсказанные маски с наложением ground truth контуров
* Предсказывать 2 сегментационные маски (изображение с двумя каналами): (1) маска (как сейчас) и (2) контур маски

Реализовано:
* Вычислил коэф. Дайса.
* Визуализировал плохо предсказанные маски с наложением ground truth контуров
* Обработал контуров, создание нового датафрейма с контурами, изменение UnetDataModule, создание UnetDataModule 

[commit](https://github.com/AdelChernyatov/Course_work/commit/85f2fb48ba55aedb536a58db520e26fe6796db94)

## 29.11 - 11.12 

Запланировано:
* Распределить код по файлам
* Подстроить процесс обучения под 2 сегментационные маски
* CLearML внедрить
* Обучить модель

Реализовано:
* Распределил код по файлам
* Подстроил процесс обучения под 2 сегментационные маски
* CLearML внедрить
* Обучить модель

[commit](https://github.com/AdelChernyatov/Course_work/commit/a02e6e40b15bf6524b799c224a02ba3ef8a03619)


# [Полный Отчет](https://www.evernote.com/shard/s715/sh/05847b1a-10bf-fbca-7712-c542e2f100e9/kTFh6g6MxyifS87Cd2bOKtgHfzGwYjtKJMyB1asJ0FXjFsiI_LolP_h77Q)