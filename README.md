# Oil Well Selection / Выбор нефтяных скважин

**EN**  
Developed a linear regression–based solution to identify the most profitable region for drilling new wells. The project predicts oil reserves, calculates expected profit, and evaluates risk using **Bootstrap** sampling.

**RU**  
Решение на основе линейной регрессии для выбора наиболее прибыльного региона бурения. Проект включает прогноз объёмов запасов, расчёт ожидаемой прибыли и оценку риска с помощью **Bootstrap**.

---

**Data / Данные**  
- Три датасета по 500 скважин на регион: `geo_data_0.csv`, `geo_data_1.csv`, `geo_data_2.csv`.  
- Признаки: `f0`, `f1`, `f2` (значения не раскрываются, но значимы для модели).  
- Целевая переменная: `product` — объём запасов (тыс. баррелей).  
- Данные синтетические.

---

**Methodology / Методология**  
- Model: **Linear Regression** (по условию задачи).  
- Split: 75/25 train/valid по каждому региону.  
- Metrics: средний предсказанный запас, **RMSE**.  
- Unit economics: бюджет 10 млрд ₽, цена 450 ₽/баррель (450 тыс. ₽ за единицу `product`).  
- Risk analysis: **Bootstrap** (1000 выборок), 95% CI, риск убытков (≤ 2.5%).  
- Decision: выбрать регион с наибольшей средней прибылью при допустимом риске.

---

**Key Findings / Ключевые выводы**  
- Обучены модели по каждому из трёх регионов.  
- Оценены средние запасы и RMSE; рассчитан порог безубыточности.  
- Получены распределения прибыли и вероятность убытков (Bootstrap).  
- Рекомендован регион с максимальной ожидаемой прибылью и риском ≤ 2.5%.

---

**Tech Stack / Технологии**  
Python, NumPy, Pandas, scikit-learn (LinearRegression, train_test_split, metrics), Bootstrap (NumPy), Matplotlib/Seaborn, Jupyter Notebook.

---

**How to Run / Как запустить**  
**EN**  
1) Clone  
```bash
git clone https://github.com/7Stanislav/oil-well-selection
cd oil-well-selection