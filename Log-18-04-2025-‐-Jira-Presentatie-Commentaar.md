## Slide 8 - Commentaar Frederic

Klopt helemaal, zie het TLDR tabel waarin staat dat Customer Permissions in de Project Settings die customers zijn. 

Als je bij je Test Data Quality project gaat, is er een error, 'Something Went Wrong on Our End'. Ik ben erachter gegaan, het blijkt dat Team Managed geen customers zouden moeten hebben, dus officieel: Company wel customer, team geen customer. Dit komt niet overeen met de Test Data Quality. Dus ik kijk dit ook na met de twee projecten die Vincent mij heeft gemaakt en bij de team managed heb ik customers en company managed niet. Ik begrijp dan helemaal niks meer, dus ik maak zelf een nieuw project om te zien of misschien de twee projecten die ik heb fout zijn geconfigureerd. Dit nieuw project klopt wel volledig. Ik weet dus totaal niet wat er mis is gelopen met de twee test projecten die aan mij zijn gegeven sinds ik deze niet zelf heb geconfigureerd/geinitialiseerd, maar "normaal' dus TLDR: company → customers, team → no customers. 

Bij jou project is dit probleem trouwens ook. Ik ga er even dieper op in… Ik heb alle verschillende configuraties uitgeprobeerd, 6 verschillende projecten gemaakt en ik krijg dit probleem niet… Ik contacteer momenteel hun assistance om te zien of zij het probleem kunnen terugvinden.

### Ik heb het dus nu helemaal uitgesluisd.

1. Customer rechten op deze pagina is alleen voor project admins, niet org admins (vandaar de error ) (assistance die mij hier heeft geholpen)
2. Customers zijn dus voor company based, niet team based. Ze bestaan wel in team based maar zijn niet echt customers (limited version)
3. Waarom gebruiken we Jira alweer?
4. Data Test Quality is company based -> heeft maar 1 customer omdat?: Project Settings -> Access -> Customer Permissions -> Channel Access -> Restricted