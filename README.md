# Piramida Obrotu & Wiaderko Płynności 1–30 (PL 2026)

Interaktywny kalkulator przepływów pieniężnych firmy (100% offline / bez zewnętrznych bibliotek), pokazujący ile realnie trzeba wygenerować obrotu brutto na kasie, aby pokryć koszt etatu, podatki, marżę/narzut oraz poślizgi w spływie faktur.

**Wersja online (GitHub Pages):** https://coboliqcom.github.io/inne/

## Co liczy narzędzie
- **Koszt etatu (PL 2026):** rozróżnienie między kwotą **brutto na umowie** a **brutto-brutto** (`+20,48%` ZUS pracodawcy) wraz z klinem ZUS + zdrowotna + PIT.
- **Narzut vs Marża:** wyraźne rozdzielenie `100 × 1.3 = 130 netto` (`30%` narzutu = `23,08%` marży) od prawdziwej marży `30%` (`100 / 0.7 = 142,86 netto`).
- **VAT w obrocie i rozliczeniu z US:** podatek należny od sprzedaży, odliczenie z zakupu oraz wariant bez odliczenia VAT.
- **Wiaderko Płynności `1–30` i poślizgi tygodniowe (`+7 dni`):** symulacja salda dzień po dniu (`1..60`) z uwzględnieniem sztywnych dat wypływów (`10.` wypłaty, `15.` ZUS, `20.` zaliczka PIT/CIT i koszty stałe, `25.` VAT od faktur) oraz wpływu każdego kolejnego tygodnia opóźnienia klientów na zamrożenie gotówki i utratę rotacji.
