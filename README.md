Gym Members Exercise & Training Analysis
Ez a projekt edzőtermi tagok edzési adatainak elemzésére és gépi tanulási alapú osztályozására szolgál. 
A cél az edzéstapasztalat meghatározása különféle fizikai és edzési paraméterek alapján.

Projekt áttekintés:
A notebook egy teljes adatfeldolgozási folyamatot mutat be, beleértve:
Adattisztítás: Hiányzó értékek pótlása mediánnal és móduzzal.
Outlier kezelés: Az extrém értékek eltávolítása az IQR (Interquartile Range) módszerrel.
Feature Engineering: Új változók létrehozása (pl. BMI per óra) és kategóriák kódolása (Label Encoding, One-Hot Encoding).
Modellezés: Egy többrétegű Deep Learning modell (Keras/TensorFlow) felépítése az edzettségi szint előrejelzésére.

Adathalmaz jellemzői
Az elemzés során használt főbb oszlopok:
Demográfiai adatok: Életkor, Nem, Súly, Magasság, BMI.
Élettani adatok: Max BPM, Átlagos BPM, Nyugalmi BPM.
Edzési adatok: Edzés típusa (Yoga, HIIT, Cardio, Strength), Edzés hossza, Elégetett kalória, Edzésgyakoriság.

Alkalmazott technológiák
Python 3.x
Pandas & NumPy: Adatkezelés és numerikus számítások.
Scikit-learn: Adat-előkészítés (StandardScaler, LabelEncoder) és tanító/teszt halmaz szétválasztása.
TensorFlow/Keras: Mély tanulási modell építése.

A modell felépítése
A projekt egy szekvenciális neurális hálót használ, amely az alábbi rétegekből áll:
Bemeneti és sűrű (Dense) rétegek: Több 128, 64, 32 és 16 egységből álló ReLU aktivációs réteg.
Regularizáció: L2 regularizáció és Dropout rétegek (0.2) a túltanulás (overfitting) megelőzése érdekében.
Kimeneti réteg: Softmax aktivációs függvény a 3 tapasztalati szint (Kezdő, Középhaladó, Profi) osztályozásához.

Eredmények
A modell sparse_categorical_crossentropy veszteségfüggvénnyel és adam optimalizálóval lett tanítva. Az Early Stopping technika alkalmazásával a tanítás automatikusan leáll, amikor a validációs veszteség már nem javul tovább.
