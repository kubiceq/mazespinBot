# mazespinBot

Žartovný bot pre Reddit. V komentároch na r/formula1 hľadal meno „Mazepin“ a odpovedal „Did you mean Mazespin?“,
podľa toho, ako často sa Nikita Mazepin v sezóne 2021 pretáčal.

## Ako to funguje

1. Cez knižnicu `praw` načíta 10 najnovších príspevkov.
2. Prejde ich komentáre a hľadá slovo „mazepin“.
3. Odpovie na komentár a 10 minút počká.

Bot prejde príspevky raz a skončí. Nepamätá si, kde už odpovedal, takže pri ďalšom spustení môže odpovedať znova.

## Spustenie

```bash
pip install praw
python main.py
```

Treba si vytvoriť vlastnú aplikáciu na Reddite a doplniť jej údaje do `main.py`. Údaje patria do premenných prostredia, nie do Gitu.
Pred použitím si over pravidlá pre botov na Reddite aj v danej komunite, nevyžiadané odpovede bývajú zakázané.

Priečinok `venv/` je omylom uložené virtuálne prostredie, na beh ho netreba.

## Krok za krokom

1. **28. 3. 2021.** Prvá verzia, v deň prvých pretekov sezóny v Bahrajne, a jedna úprava.
2. **22. 12. 2026.** Toto README. Bot sa už nepoužíva.
