# CIFAR-10 при малом числе картинок: MLP, CNN и ResNet-18

Ruslan Papina, группа М25-555

Итоговый проект по свёрточным сетям. Четыре класса CIFAR-10 (airplane, automobile, cat, dog), по 500 картинок на класс для обучения. Сравниваю MLP, CNN с нуля и предобученную ResNet-18.

## Что где

- `cifar_transfer.ipynb` - всё решение с графиками и выводом, ноутбук уже выполнен
- `final_model.pth` - веса итоговой модели, имена классов и параметры предобработки
- `split.json` - индексы train, validation и test
- `metrics.csv`, `test_metrics.csv`, `inference_time.csv` - таблицы из ноутбука
- `figures/` - графики и примеры

## Результаты

Модель выбирал по validation (2000 картинок):

| Модель | Параметров | Val accuracy | Val macro-F1 | Лучшая эпоха | Инференс 1 картинки, мс |
|---|---:|---:|---:|---:|---:|
| MLP | 820 100 | 0.622 | 0.612 | 19 | 1.3 |
| CNN (Dropout 0.5) | 356 036 | 0.802 | 0.802 | 57 | 2.3 |
| ResNet-18, frozen backbone | 11 178 564 | 0.901 | 0.901 | 19 | 22.6 |
| ResNet-18, partial fine-tuning | 11 178 564 | 0.927 | 0.927 | 3 | 28.9 |

Итоговая модель: ResNet-18 с дообученным `layer4`. На test (4000 картинок, один запуск) accuracy и macro-F1 0.916. Три четверти ошибок приходятся на перепутанных кошек и собак.

![матрица ошибок](figures/confusion_matrix.png)

Для CNN с нуля важнее всего оказалась аугментация, без неё macro-F1 падает с 0.787 до 0.720.

![кривые CNN](figures/cnn_curves.png)

## Как запустить

Python 3.11. CIFAR-10 (170 МБ) и веса ResNet-18 (45 МБ) скачаются сами.

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 cifar_transfer.ipynb
```

На MacBook Air M2 ноутбук считался 36 минут. Машина была занята, поэтому времена завышены.
