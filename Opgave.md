Et mekanikerværksted ønsker en applikation til registrering af kundens indleveret køretøj til reparation. Værkstedet krav er, at applikationen inkluderer køretøjets type ved registrering således at systemet selv kan matche det indleveret køretøj med en passende mekaniker.

Når en køretøjsejer leverer sit køretøj til reparation, der skal systemet registrere følgende:

Fornavn
Efternavn
TelefonNr
Bilens nummerplade
Bilens mærke
Bilens model
Bilens registrerings årgang
Køretøjtype (vælges fra enum)
Mekaniker objekt
systemet indsætter dette automatisk alt efter køretøjtype. Derfor skal systemet på forhånd (inden den køres), have følgende mekaniker objekter oprettet:
        Fornavn: Martin                      Fornavn: Thomas                                Fornavn: Henrik

        Efternavn: Jensen                   Efternavn: Hansen                              Efternavn: Nielsen

        TlfNr : 11111111                     TlfNr: 22222222                                 TlfNr: 33333333

       Opgave: Bilmekaniker            Opgave: Motorcykelmekaniker       Opgave: Lastbilmekaniker

       (Opgave skal vælges fra enum)

    Tips: Alle de indtastet data skal indkapslet i passende klasser:

Kundens info i sin klasse
Køretøjs info i sin klasse
Men denne klasse skal indeholde kundens oplysninger
Mekaniker info i sin klasse
Klasserne må ikke samfaldende property, så skal der implementeres arv
Ved slutning på en køretøjregistrering skal applikation udskrive alle registreret køretøj ud i konsollen og er klar til nye registreringer. Altså ALLE køretøj som er blevet registeret plus den sidst registeret, ikke kun den sidst registreret.

Konsollen skal tilbyde ud over at opret en ny kunde, også en søg funktion som modtager et fuldnavn som parameter.

Hvis en kundes navn indtastes, skal konsol vise mekaniker navn og de køretøjer han arbejder på.
Hvis en mekaniker navn indtastes, skal konsol vise navnene mærke/model af de køretøjer han arbejder på, samt ejerens telefonnummer.
TIPS: Søg metode skal være abstrakt.