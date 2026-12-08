# Python-Parser-CVEs

![License](https://img.shields.io/github/license/svetlyobg/Python-Parser-CVEs)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/Python-Parser-CVEs)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/Python-Parser-CVEs)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/Python-Parser-CVEs)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/Python-Parser-CVEs)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/Python-Parser-CVEs)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

![CVE Analyzer screenshot (demo data)](docs/screenshot.png)

[Български](#български) · [English](#english)

---

## Български

Малки Python скриптове и една HTML страница за работа със списъци от CVE: извличане на CVE от уеб страница и от PDF, сравняване на два списъка и анализ на експорт от RMM платформа.

### Съдържание

| Папка / файл | Какво прави |
|---|---|
| `Combined-Script/` | Пуска последователно `KB-Correlation.py`, `PDF-Parser.py` и `Compare-CVE-Txt-Files.py` |
| `Parse PDF/PDF-Parser.py` | Намира всички уникални CVE в PDF и ги записва в `unique_cves_parsed_from_pdf.txt` |
| `Compare-CVE-Lists/` | Сравнява два текстови списъка: общите CVE отиват в `Compared-ApplicableFindings.txt`, останалите в `Compared-NotFindings.txt` |
| `KB-Correlation.py` | Изтегля страница от nciipc.gov.in и записва CVE от таблицата в `<месец>.txt` |
| `RMM-Vulnerabilities.py` | Чете `RMM-Vulnerabilities.html` и го експортира в `cve_details.csv` |
| `HTML_CVE_checker/CVE_analyzer.html` | Страница в браузъра: зарежда HTML експорт и по избор `.txt` със CVE, изкарва статистика и Excel отчет. Работи локално, без сървър |

### Изисквания

- Python 3
- `pip install beautifulsoup4 requests pymupdf`
- За `CVE_analyzer.html`: съвременен браузър (зарежда библиотеката SheetJS от cdnjs, затова иска интернет)

### Употреба

```bash
# PDF -> списък с уникални CVE (PDF-ът трябва да е в същата папка)
cd "Parse PDF"
python PDF-Parser.py

# Сравнение на два списъка
cd Compare-CVE-Lists
python Compare-CVE-Txt-Files.py

# Всичко наведнъж
cd Combined-Script
python Combined-Script.py
```

`Combined-Script.py` изтегля CVE списък в `List1.txt` (**дописва** в него при всяко пускане), чете `UPDATED_CVE_LIST0512_0512.pdf` и сравнява двата резултата. Адресът и името на PDF файла са зададени в самите скриптове.

За анализатора отвори `HTML_CVE_checker/CVE_analyzer.html` в браузър, качи HTML експорта (стъпка 1), по избор `.txt` със CVE (стъпка 2), натисни **Analyze & Export Excel** и после **Download Excel**.

### Внимание

- Скриптовете са с твърдо зададени имена на файлове и URL: промени ги в кода за друг месец или друг PDF.
- Не качвай в repo-то експорти с реални данни за клиенти или машини.

### Лиценз

[MIT](LICENSE)

---

## English

Small Python scripts and one HTML page for working with CVE lists: extracting CVEs from a web page and from a PDF, comparing two lists, and analysing an export from an RMM platform.

### Contents

| Folder / file | What it does |
|---|---|
| `Combined-Script/` | Runs `KB-Correlation.py`, `PDF-Parser.py` and `Compare-CVE-Txt-Files.py` in sequence |
| `Parse PDF/PDF-Parser.py` | Finds all unique CVEs in a PDF and writes them to `unique_cves_parsed_from_pdf.txt` |
| `Compare-CVE-Lists/` | Compares two text lists: common CVEs go to `Compared-ApplicableFindings.txt`, the rest to `Compared-NotFindings.txt` |
| `KB-Correlation.py` | Downloads a page from nciipc.gov.in and saves the CVEs from its table to `<month>.txt` |
| `RMM-Vulnerabilities.py` | Reads `RMM-Vulnerabilities.html` and exports it to `cve_details.csv` |
| `HTML_CVE_checker/CVE_analyzer.html` | Browser page: load an HTML export and optionally a `.txt` of CVEs, get statistics and an Excel report. Runs locally, no server |

### Requirements

- Python 3
- `pip install beautifulsoup4 requests pymupdf`
- For `CVE_analyzer.html`: a modern browser (it loads SheetJS from cdnjs, so it needs internet access)

### Usage

```bash
# PDF -> list of unique CVEs (the PDF must be in the same folder)
cd "Parse PDF"
python PDF-Parser.py

# Compare two lists
cd Compare-CVE-Lists
python Compare-CVE-Txt-Files.py

# Everything in one go
cd Combined-Script
python Combined-Script.py
```

`Combined-Script.py` downloads a CVE list into `List1.txt` (it **appends** on every run), reads `UPDATED_CVE_LIST0512_0512.pdf` and compares the two results. The URL and the PDF file name are hard-coded in the scripts.

For the analyser, open `HTML_CVE_checker/CVE_analyzer.html` in a browser, upload the HTML export (step 1), optionally a `.txt` of CVEs (step 2), click **Analyze & Export Excel**, then **Download Excel**.

### Warnings

- File names and URLs are hard-coded: edit them in the code for another month or another PDF.
- Do not commit exports containing real client or machine data.

### License

[MIT](LICENSE)
