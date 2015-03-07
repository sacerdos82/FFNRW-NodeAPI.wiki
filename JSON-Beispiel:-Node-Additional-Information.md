    {
	"ID": "111",
	"HWID": "e124f569c99a",
	"Owner": "Name oder Unternehmensname des Knotenbetreibers",
	"Street": "Straße und Hausnummer",
	"Zip": "Postleitzahl",
	"City": "Stadt",
	"Phone": "Telefonnummer",
	"Email": "Email-Adresse",
	"Website": "URL der Webseite",
	"OpeningHours": {
		"Monday": "0:00 - 24:00",
		"Tuesday": "0:00 - 24:00",
		"Wednesday": "0:00 - 24:00",
		"Thursday": "0:00 - 24:00",
		"Friday": "0:00 - 24:00",
		"Saturday": "0:00 - 24:00",
		"Sunday": "0:00 - 24:00"
	},
	"Description": "Beschreibung oder Werbetext",
	"LogoURL": "URL zum Logo. Muss ein Bild sein.",
	"News": [
		{
			"Date": "01.01.2015",
			"Headline": "Überschrift 1",
			"Description": "Text 1"
		},
		{
			"Date": "02.02.2015",
			"Headline": "Überschrift 2",
			"Description": "Text 2"
		}
	]
    }

* Felder, die in der Datei fehlen werden von der API dennoch ausgegeben. Allerdings leer. 
* Die API prüft ob die einzelnen Felder Quellcode enthalten und entfernt diesen. 
* URLs und Emails werden via RegEx geprüft. Tauchen Fehler auf bleibt das Feld in der Ausgabe leer. 
* Es können beliebig viele News hinterlegt werden. Taucht in einem der Blöcke ein Fehler auf - beispielsweise ein falsch gesetzter Index - wird der komplette Block nicht ausgegeben.
* Die Angabe von ID und HWID soll sicher stellen, dass die hinterlegte Datei auch wirklich zu dem genannten Knoten gehört. Diese Angaben werden nicht mit ausgegeben.