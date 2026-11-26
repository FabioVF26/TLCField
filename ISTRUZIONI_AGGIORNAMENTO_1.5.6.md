# TLC Field 1.5.6 – Preparazione della build GitHub Actions

## Modifiche rispetto al sorgente 1.5.5
- `app/build.gradle.kts`: `versionCode = 21`, `versionName = "1.5.6"`.
- Nessuna modifica funzionale al codice Kotlin.
- Rimosso il vecchio file `app-debug.apk` dalla copia del progetto: non era una build 1.5.6.

## Compilazione con GitHub Actions
1. Caricare il contenuto del progetto (NON il file ZIP come unico file) nel repository GitHub, mantenendo `.github/workflows/build-apk.yml`.
2. Avviare il workflow `Build APK` dal ramo aggiornato.
3. Scaricare l'artifact `TLCField-debug-apk` e verificare che il nuovo APK riporti `versionCode 21`.

## ATTENZIONE – firma e dati sul Motorola
Il workflow usa `assembleDebug` senza una chiave stabile specificata. I runner GitHub ospitati sono effimeri: una nuova build debug può avere una firma diversa dalla versione 1.5.5 installata, anche se il package ID coincide e il versionCode è maggiore.

NON disinstallare l'app 1.5.5 e NON utilizzare `adb install -d`, `adb uninstall`, né `pm clear`.
Prima dell'installazione bisogna disporre della stessa chiave di firma privata usata per l'APK 1.5.5 oppure verificare e predisporre un'esportazione integrale e un ripristino collaudato dei dati locali (interventi, foto e PDF). La chiave privata non è recuperabile dall'APK.

La presenza del workflow e l'aumento di versionCode NON garantiscono un aggiornamento installabile.

## Verifica Windows quando la firma sarà disponibile
`adb install -r <file_apk_compilato>`

Non tentare un downgrade e non caricare chiavi private in repository pubblico.
