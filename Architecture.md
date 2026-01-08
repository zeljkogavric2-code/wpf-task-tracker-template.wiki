* Domain model
* Services
* Business rules
* Data Persistance
* Loggging 



Opišite strukturu aplikacije i njene slojeve.

Objasnite ulogu:
- UI (View)
- ViewModel
- Services
- Infrastructure
- Models

Aplikacija je organizovana po slojevima i prati MVVVM obrazac.
Struktura projekta je:
* UI
 Sadrzi XAML prikaz aplikacije (View)
 UI je zaduzen iskljucivo za prikaz, ne sadrzi nikakva poslovna pravila

* ViewModels
 Povezuje UI sa poslovnom logikom
 Sadrzi podatke i komande koje UI koristi

* Services
 Sadrzi poslovnu logiku aplikacije
 Ovde se nalaze validacije i pravila rada

* Infrastructure 
 Sadrzi tehnicke delove sistema, kao sto su cuvanje podataka, logovanje i klasa za kreiranje komandi

* Models
 Sadrzi domenske modele koji predstavljaju podatke aplikacije