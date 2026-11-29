# Generiske eksempler
## App: gemme en note offline
Invariant: accepteret note må ikke forsvinde lydløst. Håndhævelse: atomisk lokal lagring, eksplicit fejl, recovery. Test: afbryd skrivning og genstart. En bestået test er evidens for det testede tilfælde, ikke universel garanti.
## Web: adgang til dokumenter
Invariant: bruger A kan ikke læse bruger B's dokument. Håndhævelse i serverens autorisation, ikke kun skjult knap. Test direkte API-kald med forkert ejer.
## Integration: retry
Invariant: et gentaget kald må ikke oprette dobbelt faktura. Idempotensnøgle og reconciliation; test samtidige retries.
## Overdragelse
Ny agent læser Living Brain, sammenholder status med git/test, opdager forældet påstand og retter autoritativ status før videre arbejde.
## Valgkort
Anbefaling først med begrundelse, et reelt alternativ, Andet og separat valgfri kommentar. Kommentar alene er ikke accept.
