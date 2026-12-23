# Oasi — Vivere bene con il diabete

Sito statico educativo in italiano, con guida al diabete, atlante alimentare indicativo, pasti, attività, diario glicemico, promemoria e archivio clinico.

## Avvio

Pubblicabile con GitHub Pages dalla radice del branch principale (Settings → Pages → Deploy from a branch). Per test in locale: `python -m http.server 8000` e aprire `http://localhost:8000`. Nessuna dipendenza esterna.

## Dati personali

**Non inserire mai dati sanitari nel repository.** L'app mostra uno schema farmaci riportato anonimizzato e non verificato, senza collegarlo a una persona. Non è una prescrizione. Lo schema può essere copiato nel diario o importato da un file JSON locale; le voci rimangono inattive fino alla verifica della prescrizione. Il diario personale si inizializza nel browser con una password di almeno 12 caratteri oppure un PIN locale di quattro cifre. Il PIN non è preimpostato e offre protezione limitata; per dati sanitari e backup è consigliata una password lunga. Il codice non viene pubblicato né inviato al server. Le informazioni sono cifrate con AES-GCM e PBKDF2-SHA-256 (600.000 iterazioni) in IndexedDB. I backup sono cifrati; CSV e copie dei referti scaricati non lo sono. I dati non sono sincronizzati tra dispositivi. GitHub Pages condivide l'origine tra repository dello stesso account: usa un dispositivo fidato e blocca il diario dopo l'uso; una pubblicazione su dominio isolato o uso offline è preferibile per dati particolarmente riservati. Non esiste recupero della password o del PIN; è possibile modificarli mentre la cassaforte è aperta, previa verifica del codice attuale. Dopo il cambio occorre scaricare un nuovo backup.

## Limiti

Contenuti educativi, menù e quantità d'esempio non sono piani nutrizionali personalizzati. I valori dell'atlante sono stime illustrative e non valori di glucosio, da verificare con fonti alimentari ed etichette; non utilizzare per calcolo clinico. Le terapie devono essere validate con il prescrittore. Il promemoria è visibile nell'app aperta, non invia notifiche quando chiusa. Nessun dato di esempio viene inventato nei grafici. Gli oggetti salvati in memoria sono rimossi dall'interfaccia bloccando la cassaforte. Il sito non è un dispositivo medico e non è stato sottoposto a un audit di sicurezza indipendente.

## Fonti

- https://www.epicentro.iss.it/diabete/
- https://diabetes.org/sites/default/files/2025-07/Nutrition_DFH_Diabetes-Plate-Flyer.pdf
- https://www.alimentinutrizione.it/tabelle-nutrizionali
- https://fdc.nal.usda.gov/
- https://www.cdc.gov/diabetes/treatment/treatment-low-blood-sugar-hypoglycemia.html
- https://medicinali.aifa.gov.it/
