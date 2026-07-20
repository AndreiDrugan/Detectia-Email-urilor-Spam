# Detecția Email-urilor Spam (NLP / Text Classification)

O soluție de clasificare NLP (Natural Language Processing) pentru identificarea email-urilor de tip spam. Pipeline-ul folosește vectorizarea TF-IDF pentru extragerea caracteristicilor din textul email-urilor și un clasificator `LinearSVC` pentru separarea rapidă și eficientă a claselor.

## Structura proiectului

- `main.ipynb` — Pipeline-ul NLP: preprocesarea textului, transformarea TF-IDF, antrenarea modelului `LinearSVC` și generarea predicțiilor.
- `.gitignore` — Ignoră fișierele mari de date (`train.csv`, `test.csv`) și fișierul de ieșire (`submission.csv`).

## Abordare Tehnică

1. **Reprezentarea Textului (Vectorizare):**
   - Utilizarea `TfidfVectorizer` din scikit-learn pentru a converti conținutul text în matrice de frecvență TF-IDF (Term Frequency-Inverse Document Frequency). Aceasta penalizează cuvintele comune și scoate în evidență termenii specifici mesajelor spam.
2. **Modelare:**
   - Utilizarea `LinearSVC` (Linear Support Vector Classification), un algoritm recunoscut pentru performanțe excelente pe date textuale cu dimensionalitate mare (sparse matrices) și timp extrem de rapid de antrenare.
3. **Export:**
   - Maparea predicțiilor pe ID-urile `sample_id` și exportarea rezultatelor în `submission.csv`.

## Cum se rulează

1. Clonează repository-ul.
2. Adaugă fișierele `train.csv` și `test.csv` în directorul rădăcină.
3. Instalează dependențele:
   ```bash
   pip install pandas numpy scikit-learn
   ```
