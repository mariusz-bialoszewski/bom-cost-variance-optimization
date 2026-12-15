# Analiza Odchyleń Kosztowych BOM i Optymalizacja R&D (Power BI & Excel)

### 🚀 [Kliknij tutaj, aby otworzyć interaktywny dashboard na żywo (Live Demo)](https://mariusz-bialoszewski.github.io/bom-cost-variance-optimization/)
*(Zawiera interaktywne filtry, symulator What-If, wykres kaskadowy i alerty przekroczeń — działa bezpośrednio w przeglądarce bez Power BI.)*

[![Podgląd dashboardu BOM](screenshots/power-bi-1.PNG)](https://mariusz-bialoszewski.github.io/bom-cost-variance-optimization/)

Kompleksowe studium przypadku z obszaru **controllingu produkcji oraz optymalizacji kosztów materiałowych (Bill of Materials)**, zaprojektowane w **Power BI Desktop** oraz **Microsoft Excel 365**.

Projekt odpowiada na dwa kluczowe pytania biznesowe:
1. **Dlaczego koszty materiałów przekroczyły budżet o 1,43 mln zł (+4,41%)** i w jakim stopniu wynika to ze wzrostu cen zakupu surowców, a w jakim z odchyleń zużycia na produkcji?
2. **Które projekty zamienników materiałowych R&D warto wdrożyć w pierwszej kolejności**, aby zmaksymalizować roczne oszczędności przy kontrolowanym nakładzie inwestycyjnym (CAPEX) i krótkim okresie zwrotu?

---

## Podgląd raportów (Power BI & Excel)

### 1. Power BI – Analiza odchyleń kosztowych BOM (Strona 1)
![Power BI - Analiza Odchyleń Kosztowych BOM](screenshots/power-bi-1.PNG)

### 2. Power BI – Optymalizacja R&D i Symulacja Scenariuszy (Strona 2)
![Power BI - Optymalizacja R&D i Symulacja Scenariuszy](screenshots/power-bi-2.PNG)

### 3. Microsoft Excel – Dashboard wykonawczy i model kalkulacyjny
![Excel - Dashboard wykonawczy KPI i wnioski](screenshots/excel-1.PNG)
![Excel - Tabele odchyleń i ocena wariantów R&D](screenshots/excel-2.PNG)
![Excel - Wizualizacje odchyleń i symulacji CAPEX](screenshots/excel-3.PNG)

---

## Kluczowe wyniki i wnioski biznesowe

### Diagnoza odchyleń budżetowych (Plan vs Rzeczywistość)
* **Skala przekroczenia:** koszt rzeczywisty wyniósł **33 767 384 zł** wobec planowanych **32 340 502 zł**, co daje łączne odchylenie na poziomie **+1 426 882 zł (+4,41%)**.
* **Dekompozycja (cena vs zużycie):** **74,1% odchylenia (1 056 731 zł)** wynika ze wzrostu cen zakupu materiałów, natomiast **25,9% (370 151 zł)** pochodzi z odchyleń ilościowych (zużycia materiałowego).
* **Profil zakładów produkcyjnych:** zakład **Nowy Sącz** generuje **59%** kwoty odchylenia (**834 972 zł**, `+4,29%`), natomiast zakład **Mielec** ma wyższą dynamikę przekroczenia (**591 910 zł**, `+4,59%`) oraz znacznie większy udział odchylenia zużycia (**42%** wobec **15%** w Nowym Sączu).
* **Sezonowość i grupy materiałowe:** szczyt odchyleń przypada na **2026-Q3 (502 tys. zł, 35% całości)** oraz **2026-Q2 (437 tys. zł)**. Głównymi generatorami kosztów są **Drewno (+555 tys. zł, +10,0%)**, **Metal i okucia (+550 tys. zł)** oraz **Szkło**, podczas gdy **Tworzywa** zamknęły okres poniżej planu (**-115 tys. zł**).

### Rekomendacje wdrożeniowe R&D i analiza wrażliwości (What-If)
Z **7 ocenionych projektów zamienników materiałowych** (`WAR-01` – `WAR-07`, łączny CAPEX `1 330 000 zł`) wyłoniono **4 warianty priorytetowe** rekomendowane do natychmiastowego wdrożenia:

| ID | Produkt docelowy | Zamiennik materiałowy | CAPEX (PLN) | Roczna oszczędność (PLN) | Okres zwrotu | Rekomendacja |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- |
| **WAR-01** | Okno dachowe drewniane FTP-V U3 78x118 | Drewno sosnowe klejone na mikroczepy (klasa B+) | 115 000 | 322 585 | 4,3 mies. | **WDROŻYĆ (Priorytet)** |
| **WAR-04** | Schody strychowe drewniane LWK Komfort 70x120 | Drabinka sosnowo-bukowa zoptymalizowana | 180 000 | 436 699 | 4,9 mies. | **WDROŻYĆ (Priorytet)** |
| **WAR-02** | Okno dachowe drewniane FTP-V U3 78x118 | Oblachowanie aluminiowe powlekane poliestrem | 145 000 | 218 271 | 8,0 mies. | **WDROŻYĆ (Priorytet)** |
| **WAR-03** | Okno dachowe PVC PTP-V U4 78x140 | Pakiet 3-szybowy z ciepłą ramką kompozytową | 195 000 | 284 241 | 8,2 mies. | **WDROŻYĆ (Priorytet)** |
| **WAR-05** | Okno uchylno-obrotowe FPP-V preSelect U5 78x140 | Pakiet 4-szybowy z cieńszym szkłem 3 mm | 340 000 | 290 844 | 14,0 mies. | WARUNKOWO (Negocjuj CAPEX) |
| **WAR-07** | Kołnierz uszczelniający EZV-A 78x118 | Uszczelka TPE zgrzewalna w narożach | 95 000 | 67 340 | 16,9 mies. | WARUNKOWO (Negocjuj CAPEX) |
| **WAR-06** | Markiza zewnętrzna elektryczna AMZ Solar 78x118 | Tkanina markizowa poliestrowa PVC-free + PV Gen2 | 260 000 | 116 225 | 26,8 mies. | ODRZUCIĆ (Zbyt długi zwrot) |

* **Efekt portfela priorytetowego (`WAR-01` – `WAR-04` przy 100% realizacji):** **1 261 795 zł** rocznej oszczędności przy nakładzie **CAPEX 635 000 zł** — średni okres zwrotu wynosi **6,0 mies.**, a nierozwiązane odchylenie spada do **165 087 zł** (redukcja o **88,4%**).
* **Symulator scenariuszy What-If:** przy konserwatywnej realizacji oszczędności na poziomie **70%** zwrot inwestycji nadal mieści się w **8,6 mies.**, a w wariancie pesymistycznym (**50%**) wynosi **12,1 mies.**

---

## Wykorzystane narzędzia i techniki analityczne

* **Power BI Desktop:**
  * Modelowanie danych w **schemacie gwiazdy** (tabele faktów kosztów BOM i wariantów R&D połączone ze słownikami produktów, grup materiałowych i okresów).
  * Zaawansowane miary **DAX** do dekompozycji odchyleń cenowych i ilościowych (`SUMX`, `CALCULATE`, `DIVIDE`, `ALLSELECTED`).
  * **Custom Time Intelligence** (dynamika kwartał do kwartału – QoQ – zbudowana bez dedykowanej tabeli kalendarza).
  * Interaktywny parametr **What-If** (`Realizacja oszczędności %`) dynamicznie przeliczający oszczędności, okres zwrotu (Payback) oraz pozostałe odchylenie budżetowe.
* **Microsoft Excel 365:**
  * **Power Query** do importu, czyszczenia i standaryzacji surowych plików `.csv`.
  * **Power Pivot** oraz tabele przestawne z polami obliczeniowymi odchyleń kwotowych i procentowych.
  * Dashboard wykonawczy z fragmentatorami, paskami danych oraz formatowaniem warunkowym statusów rekomendacji.

---

## Struktura repozytorium

```text
bom-cost-variance-optimization/
├── data/            # Surowe tabele źródłowe (.csv) użyte w modelu
├── excel/           # Skoroszyt Excel (.xlsx) z modelem Power Query / Power Pivot i dashboardem
├── powerbi/         # Plik źródłowy raportu Power BI Desktop (.pbix)
├── screenshots/     # Zrzuty ekranu raportów Power BI oraz dashboardu Excel (.PNG)
├── docs/            # 2-stronicowy eksport raportu Power BI w formacie PDF
└── README.md        # Dokumentacja projektu i podsumowanie wyników
```

---

## Informacja o danych
*Projekt jest autorskim studium przypadku przygotowanym w celach analitycznych i rekrutacyjnych. Wszystkie dane liczbowe, ceny materiałów oraz parametry projektów R&D mają charakter syntetyczny i zostały zamodelowane na potrzeby prezentacji warsztatu analitycznego w branży stolarki otworowej.*
