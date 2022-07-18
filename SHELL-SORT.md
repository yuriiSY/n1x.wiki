**Сортировка Шелла** — это обобщенная версия алгоритма сортировки вставками. Сначала сортируются элементы, находящиеся далеко друг от друга, и последовательно уменьшается интервал между сортируемыми элементами. Интервал между элементами сокращается в зависимости от используемой последовательности.

***
## Пример работы сортировки 
### Исходная последовательность Shell : `N/2 , N/4 , …, 1`
1. Исходный массив
![Исходный массив](https://cdn.programiz.com/cdn/farfuture/oCTu5VnBtOj-EguONZh7omUmqK57UWdv7K140UW58u0/mtime:1582112622/sites/tutorial2program/files/shell-sort-0.0.png)
2. Переставьте элементы с интервалом n/2 
![](https://cdn.programiz.com/cdn/farfuture/DTqGWkBqy4Ui0eRi_qNJE1pothruM99CpS6N1ziBhy8/mtime:1582112622/sites/tutorial2program/files/shell-sort-0.1.png)
![](https://cdn.programiz.com/cdn/farfuture/RM9zyvnjAlLBN2f6qyrZOZGf3Z0hDuSEo1XU95UAaQs/mtime:1582112622/sites/tutorial2program/files/shell-sort-0.2.png)
3. Переставьте элементы с интервалом n/4
![](https://cdn.programiz.com/cdn/farfuture/mWN26SdYDVUrjxrxkn_LMQAnuBMIOeK1Rafy8bOb-FQ/mtime:1582112622/sites/tutorial2program/files/shell-sort-0.3.png)
![](https://cdn.programiz.com/cdn/farfuture/D1p118uTKPJe0dW5hiapQSVzoclNdhjrlL8312Q9m7M/mtime:1619172539/sites/tutorial2program/files/shell-sort-step_4.png)
4. Переставьте элементы с интервалом n/8
![](https://cdn.programiz.com/cdn/farfuture/k4hVaQ09MUohD3kYSLzRMTCwsbW_DjarXxW2r-JVuHk/mtime:1619172531/sites/tutorial2program/files/shell-sort-step_5.png) 