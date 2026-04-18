# Luontopeli - Android-sovellus

## 🚀 Toteutetut ominaisuudet

### Perusominaisuudet (Viikot 1–7)
*   **Material 3 UI:** Moderni käyttöliittymä dynaamisella navigoinnilla (Kartta, Kamera, Löydöt, Tilastot, Profiili).
*   **Liikkeenseuranta:** Reaaliaikainen askelmittari (Step Detector) ja kuljetun matkan laskenta.
*   **Kamera & ML Kit:** CameraX-integraatio ja laitteella tapahtuva koneoppiminen (Image Labeling) luontokohteiden tunnistamiseen.
*   **Karttanäkymä:** OpenStreetMap (osmdroid) GPS-seurannalla, reitin piirrolla (Polyline) ja havaintojen näyttämisellä markkereina.
*   **Offline-first arkkitehtuuri:** Room-paikallistietokanta varmistaa toiminnan ilman verkkoyhteyttä.
*   **Viimeistely:** Splash Screen API -tuki, adaptiiviset ikonit ja ProGuard-optimointi.

### Lisäominaisuudet (Arvosana 5)
*   **Firebase-integraatio:** Anonyymi kirjautuminen (Auth) ja löytöjen reaaliaikainen synkronointi pilveen (Firestore).
*   **Löydöt kartalla:** NatureSpot-merkit (Markerit) näkyvät kartalla.
*   **Kommentointi:** Mahdollisuus lisätä vapaamuotoisia muistiinpanoja jokaiseen luontolöytöön.
*   **Laajennettu tunnistus:** ML Kit tunnistaa kasvien lisäksi myös eläimet, linnut, hyönteiset ja sienet.
*   **Käyttäjäprofiili:** Erillinen näkymä käyttäjätiedoille ja käyttäjäm tilastojen tarkasteluun.

## 🛠 Teknologiat
*   **Kieli:** Kotlin
*   **UI:** Jetpack Compose
*   **DI:** Dagger Hilt
*   **Tietokanta:** Room, Firebase Firestore
*   **Kamera:** CameraX
*   **Koneoppiminen:** Google ML Kit
*   **Kartat:** osmdroid
