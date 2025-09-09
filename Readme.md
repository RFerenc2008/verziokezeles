# Verziókezelés git

- helyi repo létrehozása:
    
    > git init 

- ellenőrzés: milyen fájlok változtak(az előző verzióhoz képest)
    > git status
- előkészítjük(stage=színpad) az új verziót, minden fájlt amiben történt módosulás:
    > git add .
- ellenőrzünk:
    > git status
- felhasználónév beállítása:
    > git config user.name RFerenc2008
- email cím beállítása:
    >git config user.eamil "ferencracz008@gmail.com"
- az új verzió megszületése:
    > git commit -m "first commit"
- távoli repo létrehozása(GitHub)