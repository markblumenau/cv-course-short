# Основы компьютерного зрения

Лекции, практические ноутбуки и домашние задания курса.

## Лекции и семинары

| Тема | Лекция | Семинары | Анимации |
| --- | --- | --- | --- |
| Камера и изображение | [PDF](lectures/01_Камера_и_изображение.pdf) | [Калибровка камеры и PSF](seminars/01_Камера_калибровка_PSF.ipynb) | [Rolling shutter](lectures/gifs/01_Камера_и_изображение_слайд_24_1.gif) |
| Классическое компьютерное зрение | [PDF](lectures/02_Классическое_CV.pdf) | [Фильтры, границы, морфология](seminars/02_Фильтры_границы_морфология.ipynb) | [Свёртка](lectures/gifs/no_padding_no_strides.gif), [Преобразование Хафа](lectures/gifs/hough_transform.gif), [Голосование Хафа](lectures/gifs/02_Классическое_CV_image42.gif) |
| Vision Transformer | [PDF](lectures/03_ViT.pdf) | | |
| DETR | [PDF](lectures/04_DETR.pdf) | [DETR с нуля](seminars/04_DETR_с_нуля.ipynb) | |
| SSL. Контрастивные методы | [PDF](lectures/05_SSL_контрастивные_методы.pdf) | | [SimCLR](lectures/gifs/05_SSL_контрастивные_методы_слайд_15.gif) |
| SSL без негативов | [PDF](lectures/06_SSL_без_негативов.pdf) | | [DINOv2 на видео](lectures/gifs/06_SSL_без_негативов_слайд_35.gif) (28 МБ) |
| Оценка позы человека | [PDF](lectures/07_Оценка_позы.pdf) | | [Поза на видео](lectures/gifs/07_Оценка_позы_слайд_28.gif) (8 МБ) |

Анимации к лекциям лежат в [lectures/gifs](lectures/gifs/).

## Домашние задания

| Задание | Что понадобится |
| --- | --- |
| [ДЗ 1. Калибровка камеры и PSF](homeworks/HW1/HW1_Camera_PSF.ipynb) | Скачайте [calibration.zip](homeworks/HW1/calibration.zip) и положите в рабочую папку ноутбука. Достаточно CPU. |
| [ДЗ 2. Что видит VLM](homeworks/HW2_VLM.ipynb) | Подготовьте собственные фотографии и разметку по инструкции в ноутбуке. Для полного прогона подойдёт Colab с GPU. |

Дедлайн обоих заданий: **20 декабря 2026 года, 23:59 МСК**. Работы сдаются в Peer Reviewer. Формат сдачи и критерии оценки указаны в ноутбуках.

Открывайте `.ipynb` в Jupyter или Google Colab. В начале каждого ноутбука указаны зависимости и порядок запуска.

## Проверки перед коммитом

```bash
python -m pip install pre-commit
pre-commit install
pre-commit run --all-files
```
