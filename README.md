# חיזוי עלות תביעות שנתית בביטוח רכב

פרויקט סיכום בקורס למידת מכונה  
**מגישות:** תמר גורפינקל וימית בוסקילה

## תיאור הפרויקט

בפרויקט נבנו שני מודלים לחיזוי עלות התביעות השנתית של נהג (`annual_claim_cost`), על סמך שדות הידועים לפני חתימת החוזה בלבד:

- **Elastic Net:** מודל ליניארי עם אינטראקציות בין משתנים.
- **Random Forest:** יער של 200 עצים, עם `min_samples_leaf=20`.

כל מודל נבנה ב־Pipeline משלו, שבו השלמת הערכים החסרים ושאר העיבוד נלמדים מנתוני האימון בלבד. שני המודלים הוערכו על אותם 10 קיפולי אימות צולב ועל סט בדיקה נפרד.

**המודל לתחרות:** Elastic Net, שמור בקובץ `model.pkl`.

## תוצאות


<table>
  <thead>
    <tr>
      <th align="right">מודל</th>
      <th align="center">RMSE<br>אימות צולב</th>
      <th align="center">MAE<br>אימות צולב</th>
      <th align="center">R²<br>אימות צולב</th>
      <th align="center">RMSE<br>סט בדיקה</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="right">חיזוי הממוצע</td>
      <td align="center">7,552</td>
      <td align="center">—</td>
      <td align="center">—</td>
      <td align="center">7,536</td>
    </tr>
    <tr>
      <td align="right">Random Forest</td>
      <td align="center">6,513</td>
      <td align="center">3,428</td>
      <td align="center">0.256</td>
      <td align="center">6,457</td>
    </tr>
    <tr>
      <td align="right"><strong>Elastic Net</strong></td>
      <td align="center"><strong>6,406</strong></td>
      <td align="center"><strong>3,404</strong></td>
      <td align="center"><strong>0.280</strong></td>
      <td align="center"><strong>6,372</strong></td>
    </tr>
  </tbody>
</table>

## קבצים


| קובץ | תוכן |
|---|---|
| `notebook.ipynb` | הקוד המלא של שני המודלים: עיבוד, אימון, הערכה, ניתוח שגיאות והוגנות |
| `model.pkl` | מודל ה־Elastic Net המאומן, כולל ה־Pipeline שלו |
| `dataset_class.csv` | נתוני הפרויקט |
| `report.pdf` | הדוח המסכם |
| `requirements.txt` | הספריות והגרסאות |
| `experiments` | מחברות הניסויים שקדמו למודלים הסופיים |

## דרישות

Python 3.12, המודל נשמר בגרסה 3.12.7. הספריות מפורטות ב־`requirements.txt`.

## הוראות הרצה

התקנת הספריות:


```bash
pip install -r requirements.txt
```

יש לוודא ש־`dataset_class.csv` נמצא באותה תיקייה של המחברת, ולהריץ את כל התאים לפי הסדר (Run All). ההרצה יוצרת מחדש את `model.pkl` ואת `requirements.txt`.

## חיזוי על נתונים חדשים

אין צורך לאמן מחדש. יש להריץ במחברת את תא הייבוא הראשון ואת ארבעת התאים שמגדירים את הפונקציות `clean_and_validate_data`, `logical_imputation`, `feature_engineering` ו־`prepare_data`, ולאחר מכן:


```python
import pickle
import pandas as pd

with open("model.pkl", "rb") as f:
    model = pickle.load(f)

df_test = pd.read_csv("test.csv")
X = prepare_data(df_test)
y_pred = model.predict(X)
```
