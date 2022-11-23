<b id="docs-internal-guid-896c5ad8-7fff-631a-bb1c-eb6b25c767b3" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><p dir="ltr" style="line-height: 1.38; margin-top: 0pt; margin-bottom: 0pt;"><span style="font-size: 13pt; font-family: Arial; color: rgb(0, 0, 0); background-color: transparent; font-weight: 700; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-east-asian: normal; font-variant-position: normal; text-decoration: none; vertical-align: baseline; white-space: pre-wrap;">Kravsspecifikation:</span></p><br><div dir="ltr" align="left" style="margin-left: 0pt;">

Krav ID | Navn | Beskrivelse
-- | -- | --
F01 | Tilføjelse af bygning | Det skal være muligt at tilføje en bygning til systemet. En bygning er kendetegnet ved et unikt navn, og et antal vinduer.
F02 | Fjernelse af bygning | Det skal være muligt at fjerne en bygning fra systemet, hvorved sensorer og aktuatorer associeret med bygningen også fjernes.
F03 | Tilføjelse af sensor | Det skal være muligt at tilføje en sensor til systemet og associere denne med en bygning. En sensor er kendetegnet ved et unikt navn, en type (CO2/Temperatur) og dens nuværende værdi. Værdien er indtil videre bare en dummyværdi, da der i dette system ikke skal interfaces mod hardware.
F04 | Fjernelse af sensor | Det skal være muligt at fjerne en given sensor fra systemet, hvorved den fjernes fra den bygning som den er associeret med.
F05 | Tilføjelse af aktuator | Det skal være muligt at tilføje en aktuator til systemet og associere denne med en bygning. En aktuator er kendetegnet ved et unikt navn, en type (kun ventilation indtil videre), og dens nuværende setpunkt.
F06 | Ændring af aktuatorværdi | Det skal være muligt at ændre setpunkts-værdien for en aktuator.
F07 | Hent aktuatorværdi | Det skal være muligt at udlæse setpunktsværdien for en given aktuator.
F07 | Liste over bygninger | Det skal være muligt at hente en liste over bygninger der er tilføjet til systemet.
F08 | Liste over aktuatorer | Det skal være muligt at hente en liste over aktuatorer associeret med en given bygning.
F09 | Liste over sensorer | Det skal være muligt at hente en liste over sensorer associeret med en given bygning.
F10 | Fjernelse af aktuator | Det skal være muligt at fjerne en given aktuator fra systemet, hvorved den fjernes fra den bygning som den er associeret med.
F11 | Administrationssystem | Et system som kan administrere over sensorer og aktuatorer, samt en oversigt over bygningerne og dets indhold.

</div></b>``