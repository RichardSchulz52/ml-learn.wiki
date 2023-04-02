# Datensatz aufräumen
## Spalten entfernen mit nur einem Wert
```
unique_count = df.nunique() == 1
# set null where more than one value is present and sort them out
cols_with_one_value = unique_count.where(lambda b : b == True).dropna().index.tolist()
df = df.drop(columns=cols_with_one_value)
```
## Spalten mit Nulls
```
train_df.isnull().any().where(lambda b : b == True).dropna().index.tolist()
```
# Bilder
## Verpixeln
```
def pixalate_image(image, scale_percent = 40):
  width = int(image.shape[1] * scale_percent / 100)
  height = int(image.shape[0] * scale_percent / 100)
  dim = (width, height)

  small_image = cv2.resize(image, dim, interpolation = cv2.INTER_AREA)
  
  # scale back to original size
  width = int(small_image.shape[1] * 100 / scale_percent)
  height = int(small_image.shape[0] * 100 / scale_percent)
  dim = (width, height)

  low_res_image = cv2.resize(small_image, dim, interpolation = cv2.INTER_AREA)

  return low_res_image
```
# Neuronale Netze
## Einfaches tiefes Netz
```
import tensorflow.keras as keras
from tensorflow.keras.layers import Dense

model = keras.Sequential()
model.add(Dense(units=400, input_dim=1, activation='relu'))
model.add(Dense(units=400, activation='relu'))
model.add(Dense(units=400, activation='relu'))
model.add(Dense(units=1, activation='relu'))
```