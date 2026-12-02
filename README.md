# Odwołania2JSON

![Python 3.13](https://img.shields.io/badge/python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![Docker Compose](https://img.shields.io/badge/run-docker%20compose-2496ED?logo=docker&logoColor=white)
![Models](https://img.shields.io/badge/models-open--weights%20Mistral-FA520F)
![Tests](https://img.shields.io/badge/tests-290%20offline-brightgreen)

**LLM pipeline that classifies Polish public-procurement appeal PDFs (KIO), incl. scans via vision OCR, and extracts schema-valid JSON with a source citation per field, open-weights Mistral only.**

Built in 24 hours at **HackNation 2026** by team **DeepDive** for the challenge set by Poland's **Public Procurement Office (Urząd Zamówień Publicznych, UZP)**: turn appeal case files of the National Appeal Chamber (KIO) into structured data, without reading each case by hand.

| Result (`hybrid` mode, Ministral 3B + 8B) | |
|---|---|
| Micro-F1, 180 PDFs with reference JSON (60 cases from the organiser) | **0.984**, classification accuracy 100% |
| Micro-F1, 30 scanned PDFs (no text layer, vision OCR) | **0.922** |
| Out-of-scope documents rejected with `{}` | **12/12** (10/12 before rejection rules) |
| 150 PDFs, organiser's limit 45 min | **~3 min** for text PDFs, ~11 min worst case with scans only (8 workers) |

Measurements: [`docs/benchmark.md`](docs/benchmark.md); raw reports: [`results/full-after/`](results/full-after/report.txt) (180 PDFs), [`results/scans-after/`](results/scans-after/report.txt) (scans), [`results/neg/`](results/neg/report.json) → [`results/neg-after/`](results/neg-after/report.json) (negatives before/after rejection rules). The rest of this README after the English part is the original Polish documentation written for the jury.

## Architecture

```mermaid
flowchart LR
    PDF["PDF"] --> T{"text layer?"}
    T -- yes --> TXT["text (pypdf)"]
    T -- "no (scan)" --> OCR["vision OCR<br/>Ministral 8B<br/>page as image"]
    OCR --> TXT
    TXT --> CLS["classification<br/>Ministral 3B<br/>+ YAML hints / exclude_hints"]
    CLS -- "out of scope" --> EMPTY["{} + log entry"]
    CLS -- "class" --> EXT["extraction<br/>Ministral 8B, JSON schema from YAML<br/>value + verbatim quote per field"]
    EXT --> CIT["citation verification<br/>fuzzy match to source text<br/>value must follow from quote"]
    CIT --> VAL["UZP schema validation<br/>NIP / KRS / REGON / IBAN checksums,<br/>BZP / TED formats, dates, amounts"]
    CIT -. "problems: 1 retry with feedback, then null" .-> EXT
    VAL --> OUT["JSON per PDF"]
    OUT --> API["FastAPI<br/>src/api"]
    API --> UI["review & evaluation UI<br/>PDF with highlighted citations,<br/>per-field F1, schema editor"]
    Y[("classes/*.yaml<br/>fields, rules, hints")] -.-> CLS
    Y -.-> EXT
    Y -.-> VAL
```

- Scans are OCR'd before classification, because the classifier needs text. The engine in `src/` knows no class names: fields, prompts, rules and validators per class live in `classes/*.yaml`, and a new document type is a new YAML file (example: `classes_examples/faktura.yaml`).
- Models are called through any OpenAI-compatible endpoint (LiteLLM, vLLM, Ollama), so the whole thing runs on-prem without a GPU on the client machine. Model per task is set in `.env` (`CLASSIFY_MODEL`, `LLM_MODEL`, `VLM_MODEL`).
- Batch CLI (`python -m src run`, `input/` → `output/`) and a web app (FastAPI + static UI, nginx in Docker, optional S3/MinIO storage).

## Key design decisions

**1. Model routing per task.** Classification is an easy task, extraction and OCR of scans are hard, so each stage gets its own model: Ministral 3B classifies, Ministral 8B extracts and reads scans. On the 30 scans this routing scored **F1 0.926 vs 0.915 for 8B everywhere**, with a mean of **5.5B** parameters across the models used (8B for all-8B). The 3B model everywhere dropped to 0.864, and 3B for OCR cost 0.02 F1, so the 8B stays on OCR. On the full 180-document set the routing kept F1 at 0.984 (8B everywhere: 0.983). Smaller models mean cheaper self-hosting, which matters for a public office that must be able to install the model locally.

**2. Grounding every value in a citation.** The model returns each field as `{value, quote}`. Code (`src/citations.py`, `src/extract.py`) then checks that the quote occurs in the document text (normalised, fuzzy `partial_ratio` ≥ 85), that the value actually follows from that quote (e.g. the digits of a NIP are in the quote), and that IDs read from scans pass checksums. Any failure triggers one retry with the problems listed as feedback; what still fails becomes `null`. The policy is "don't guess": precision on the 180 documents is 0.987, and 99.4% of the returned values have a verified citation. The same quotes drive the highlights in the review UI, so a clerk can check each field against the PDF.

**3. Rejection rules for out-of-scope documents.** Case files contain other documents (KIO rulings, TED notices), and the organiser requires `{}` for them. The LLM alone accepted 2 of 12 negatives: a TED notice as a bank transfer and a KIO decision as an appeal. Instead of code, each class got `exclude_hints` in YAML (phrases such as "orzeka:" or "See the notice on TED" that, at the start of a document, rule the class out) and a sentence on what the class is not. Result: **10/12 → 12/12 rejected**, with no F1 loss on the 180 positives (0.9837 vs 0.9832). The phrases were first checked offline against all 184 PDFs so that none appears at the start of a positive document.

## Evaluation

**Data.** The organiser's synthetic set: 60 cases × 3 documents (appeal, power of attorney, bank-transfer confirmation) = 180 PDFs with reference JSON, plus 4 out-of-scope PDFs in the cases. Separately: 30 scanned PDFs without a text layer and 12 negative documents. The hidden test set uses real cases.

**Method** (`python -m src eval`, `src/evaluate.py`):
- Prediction and reference are flattened into field paths. Array items (e.g. several appellants) are paired by their key fields first, then by order.
- Values are normalised before comparison: whitespace, case folding, ISO dates, numbers.
- Equal value = TP. Wrong value = FP + FN. Missing value where the reference has one = FN. Extra value = FP. The headline number is micro-F1 over all fields.
- The report also covers per-field P/R/F1, document exact match, classification accuracy, the share of verified citations, rejected negatives, and timing with a projection for 150 PDFs.
- `python -m src sweep <config>.yaml` runs the same evaluation over model and setting variants.

**Per-class F1** (180 PDFs, `hybrid`, 36 fields; 20 fields at F1 1.000; per-field table in [`results/full-after/report.txt`](results/full-after/report.txt)):

| Class | Fields | Precision | Recall | F1 |
|---|---|---|---|---|
| Appeal (`odwolanie`) | 22 | 0.986 | 0.985 | 0.986 |
| Power of attorney (`pelnomocnictwo`) | 8 | 0.987 | 0.989 | 0.988 |
| Bank transfer (`przelew`) | 6 | 0.991 | 0.953 | 0.972 |
| **All** | 36 | 0.987 | 0.980 | **0.984** |

Weakest fields: `mocodawca[].data.imie_nazwisko` 0.857 (only 4 occurrences), `Odwolujacy[].pelnomocnik.imie_nazwisko` 0.900, `przelew_bankowy.z_rachunku` 0.919 (all 9 errors are `null` instead of a value, none is a wrong value).

**Model routing sweep** on the 30 scans ([`sweeps/routing.yaml`](sweeps/routing.yaml), results in [`results/sweep-routing/`](results/sweep-routing/summary.md), `hybrid`, 2 workers):

| Variant | Classify | Extract | OCR | Mean params | F1 | P | R | Failed docs | Verified citations |
|---|---|---|---|---|---|---|---|---|---|
| all-8b | 8B | 8B | 8B | 8.0B | 0.915 | 0.945 | 0.887 | 1 | 99.6% |
| all-3b | 3B | 3B | 3B | 3.0B | 0.864 | 0.908 | 0.825 | 0 | 92.0% |
| **cls3b-ext8b-ocr8b** | 3B | 8B | 8B | 5.5B | **0.926** | 0.946 | 0.906 | 1 | 99.3% |
| cls3b-ext8b-ocr3b | 3B | 8B | 3B | 5.5B | 0.906 | 0.920 | 0.893 | 0 | 99.3% |

The selected variant on the full set ([`sweeps/routing-full.yaml`](sweeps/routing-full.yaml), [`results/sweep-routing-full/`](results/sweep-routing-full/summary.md)): F1 0.984 (P 0.990, R 0.978), 0 failed documents, 0/4 negatives accepted. Baseline with 8B everywhere: 0.983 ([`results/sweep-big-test/`](results/sweep-big-test/summary.md)). The headline 0.922 on scans comes from a separate run with 8 workers ([`results/scans-after/`](results/scans-after/report.txt)); the gap to 0.926 is run-to-run variance. The one failing scan (`potwierdzenia/0007`) is a page the vision model cannot read.

## Quickstart

Requires Python 3.13+ and [uv](https://docs.astral.sh/uv/), plus an API key for an OpenAI-compatible endpoint that serves the models named in `.env.example` (change `OPENAI_BASE_URL` and the model names for your own LiteLLM / vLLM / Ollama).

```bash
git clone https://github.com/mateusz-kurowski/odwolania2json && cd odwolania2json
cp .env.example .env                          # then set OPENAI_API_KEY (and OPENAI_BASE_URL)
cp -r data/szablon-aplikacja/input/* input/   # sample case: a scanned appeal + an out-of-scope PDF
uv run python -m src run                      # input/ -> output/*.json, citations in trace/
uv run --extra api python -m src gui          # UI at http://127.0.0.1:8080
```

Without a key you can still run the 290 offline tests (`uv run pytest -q`) and open the UI's "Załaduj dokument demo" (demo document), which needs no model call. Docker: `docker compose up --build` (UI at <http://localhost:8080>). `python -m src check` reports what is missing in the configuration.

## Team

Team DeepDive, HackNation 2026 (21–22.11.2026). Contributions from the git history:

- **Marek Połom** ([@marekpolom](https://github.com/marekpolom)): core engine (YAML class config, classifier, extraction with citations, validators, PDF text and VLM OCR, batch pipeline and CLI), the three document classes, F1 evaluation and the sweep runner, FastAPI API, first version of the UI and Docker, error analysis and fixes.
- **Mateusz Kurowski** ([@mateusz-kurowski](https://github.com/mateusz-kurowski)): model routing per task, grounding values in citations, timing and per-document timeouts, negatives metric and `exclude_hints` rejection rules, web UI (PDF citation highlights, schema editor, evaluation views, WCAG), evaluation datasets in object storage, LiteLLM endpoint and Coolify deployment.
- **Natalia**: code review (PR #6, benchmark and fixes).

---

## Dokumentacja (PL)

Urzędnik UZP dostaje sprawę odwoławczą KIO jako kilka PDF-ów o różnym układzie, czasem skanów, i ręcznie przepisuje z nich strony, sygnatury, zarzuty i kwoty. Odwołania2JSON rozpoznaje typ każdego dokumentu (odwołanie, pełnomocnictwo, potwierdzenie przelewu) i zapisuje jego dane jako JSON zgodny ze schematem UZP, z cytatem źródłowym dla każdego pola. Nowy typ dokumentu dodaje się samym plikiem YAML, bez zmian w kodzie.

| Wynik (tryb `hybrid`, `ministral-3b` + `ministral-8b`) | |
|---|---|
| F1 na 180 PDF z referencją (60 spraw organizatora) | **0,984**, klasyfikacja 100% |
| F1 na 30 skanach (PDF bez warstwy tekstowej) | **0,922** |
| Dokumenty spoza klas odrzucone (`{}`) | **12/12** |
| Czas dla 150 PDF (limit organizatora 45 min) | **ok. 3 min** tekst, ok. 11 min same skany (`--workers 8`) |

Szczegóły pomiarów: [`docs/benchmark.md`](docs/benchmark.md).

## Uruchomienie

**1. Klucz API.** Skopiuj `.env.example` do `.env` i wklej klucz przekazany w zgłoszeniu HackTribe w `OPENAI_API_KEY=`. Adres API i modele są już ustawione.

Linux/Mac:
```bash
cp .env.example .env
```

Windows:
```bash
copy .env.example .env
```

**2. Dokumenty.** Włóż PDF-y do `input/<sprawa>/`. Wyniki pojawią się w `output/<sprawa>/<ta-sama-nazwa>.json`. Przykładowa sprawa do próby (skan odwołania i dokument spoza klas):

Linux/Mac:
```bash
cp -r data/szablon-aplikacja/input/* input/
```

Windows:
```bash
xcopy /E data\szablon-aplikacja\input input\
```

**3. Uruchom CLI**:

Linux/Mac:
```bash
./start.sh
```

Windows:
```bash
start.bat       # lub w Powershell: .\start.bat 
```

**3. [OPCJONALNIE] Uruchom aplikację (UI + API)**:

```bash
docker compose up --build   # lub `gui.bat` / `start.sh gui` 
```

**Dodatkowo**:

| Masz | Przetwarzanie `input/` → `output/` | Sprawdzenie konfiguracji | Interfejs w przeglądarce |
|---|---|---|---|
| Docker | `docker compose run --rm app` | `docker compose run --rm app check` | `docker compose up --build` → <http://localhost:8080> |
| Windows, Python 3.13+ | `start.bat` | `start.bat check` | `gui.bat` → <http://127.0.0.1:8080> |
| Linux/macOS, Python 3.13+ | `./start.sh` | `./start.sh check` | `./start.sh gui` → <http://127.0.0.1:8080> |

Skrypty `start.*` przy pierwszym uruchomieniu tworzą `.venv` i instalują `requirements.txt` (około minuty). GPU nie jest potrzebne: modele są wołane przez API.

Po przebiegu `run` wypisuje liczbę zapisanych plików, odrzuconych (`{}`) i błędów oraz czas. Szczegóły per plik: `trace/_summary.json`, cytaty źródłowe: `trace/`.

W interfejsie przeciągnij PDF-y albo kliknij „Załaduj dokument demo” (działa bez wywołania modelu). Obok podglądu PDF są pola z cytatami, a źródło każdego pola jest podświetlone w dokumencie; przełącznik „Pola / JSON” nad panelem pokazuje wynik w formacie `output/`.

**Gdy coś nie działa:** najpierw `check`. Wypisuje, czego brakuje (plik `.env`, klucz, odpowiedź każdego modelu) i co z tym zrobić.

- `BŁĄD .env` / `OPENAI_API_KEY pusty`: wróć do kroku 1.
- `Brak Pythona 3.13+`: zainstaluj z <https://www.python.org/downloads/> albo użyj Dockera.
- Port 8080 zajęty: `WEB_PORT=8081 docker compose up` albo `./start.sh gui --port 8081`.

## Jak to działa

### Przetwarzanie dokumentu

```mermaid
flowchart LR
    A["PDF<br/>input/sprawa/*.pdf"] --> B{"Warstwa<br/>tekstowa?"}
    B -- tak --> C["Tekst (pypdf)"]
    B -- "nie (skan)" --> D["OCR: model z wizją<br/>(VLM, strona jako obraz)"]
    D --> C
    C --> E["Klasyfikacja<br/>mały model (CLASSIFY_MODEL)<br/>+ hinty i wykluczenia z YAML"]
    E -- "spoza klas" --> N["{} pod oryginalną nazwą<br/>+ wpis w logu"]
    E -- "klasa z classes/*.yaml" --> F["Ekstrakcja (LLM_MODEL)<br/>schemat JSON z YAML:<br/>wartość + cytat"]
    F --> G["Weryfikacja cytatów<br/>dopasowanie przybliżone do tekstu"]
    G --> H["Walidatory i normalizacja<br/>NIP, KRS, IBAN, daty, kwoty<br/>(tryb hybrid)"]
    H --> I["output/sprawa/*.json"]
    G -.-> T["trace/<br/>cytaty, tokeny, czas"]
    Y[("classes/*.yaml<br/>pola, opisy, reguły, hinty")] -.-> E
    Y -.-> F
    Y -.-> H
```

- **Klasy to konfiguracja.** Silnik w `src/` nie zna nazw klas. Pola, opisy dla modelu, reguły i słowa kontrolne są w `classes/*.yaml`.
- **Nie zgadujemy.** Cytat spoza tekstu dokumentu albo wartość o złym formacie powoduje jedną ponowną próbę, a potem `null`.
- **Limit czasu.** Dokument, który przekroczy `DOC_TIMEOUT_S` (240 s), dostaje `{}` i wpis w logu, a reszta przebiegu idzie dalej.
- **Dwa tryby** (`EXTRACTION_MODE` lub `--mode`): `hybrid` (domyślny) to model, walidatory formatów i normalizacja; `llm_only` to sam model ze schematem i weryfikacją cytatów, do porównania F1.

### Aplikacja

```mermaid
flowchart LR
    subgraph Uzytkownik["Użytkownik"]
        U["Przeglądarka"]
        CLI["CLI: run / check / eval<br/>start.bat, start.sh, Docker"]
    end
    subgraph App["Odwołania2JSON (bez GPU)"]
        W["UI: web/<br/>statyczny HTML + JS"]
        A["API: FastAPI<br/>src/api/"]
        P["Silnik: src/<br/>OCR → klasyfikacja → ekstrakcja → walidacja"]
    end
    Y[("classes/*.yaml")]
    S[("Storage<br/>katalog storage/ lub S3/MinIO")]
    R[("data/, results/<br/>zbiory i raporty ewaluacji")]
    L["Modele open-weights<br/>API zgodne z OpenAI<br/>(LiteLLM, vLLM, Ollama)"]
    IO[("input/ → output/, trace/")]

    U --> W -- "/api" --> A --> P
    CLI --> P
    CLI <--> IO
    P --> L
    Y -.-> P
    A <-- "edycja schematów" --> Y
    A <--> S
    A -. odczyt .-> R
```

- **UI** ma cztery widoki: *Dokumenty* (wgranie, kolejka, eksport JSON/JSONL/CSV), *Przegląd* (PDF z podświetlonymi cytatami obok pól, status AI / Poprawione / Zatwierdzone), *Schematy* (edycja klasy formularzem albo w YAML, działa od następnego dokumentu bez restartu) i *Ewaluacja* (F1 per pole i różnice per dokument).
- **Docker** (`docker compose up`) to dwa kontenery: `web` (nginx, przekazuje `/api/` do API) i `api`. **Bez Dockera** (`gui`) jeden proces FastAPI serwuje API i pliki z `web/`. Kontrakt endpointów: [`docs/api.md`](docs/api.md).
- **Storage.** Bez `S3_BUCKET` wgrane PDF-y, wyniki i korekty trafiają do katalogu `storage/` (w Dockerze do wolumenu). Podłączenie S3/MinIO to tylko zmienne `S3_*` w `.env`.

## Model i dane

- Klasyfikacja: `mistralai/ministral-3b-2512` (3B). Ekstrakcja i OCR skanów: `mistralai/ministral-8b-2512` (8B, z wizją). Oba to modele open-weights, wołane przez LiteLLM zespołu. Kod nie zależy od dostawcy: zmiana modelu lub endpointu to zmiana `.env`.
- Wymagania organizatora (FAQ): model da się zainstalować lokalnie, API jest hostowane w UE, klucz dostarcza zespół.
- Dane: przykłady organizatora (`data/dane/`: 60 syntetycznych spraw, skany i dokumenty spoza klas). Wyniki na nich: [`docs/benchmark.md`](docs/benchmark.md).

## Jak dodać klasę dokumentu

Bez zmian w Pythonie. Gotowy przykład: `classes_examples/faktura.yaml`.

1. Skopiuj plik do `classes/` (nazwa pliku = `name` w środku): `cp classes_examples/faktura.yaml classes/`. To samo można zrobić w UI: *Schematy* → „+ Nowy typ”.
2. Opisz klasę:
   - `description`: po tym model rozpoznaje klasę; warto dopisać, czym klasa nie jest.
   - `hints`: słowa kontrolne, opcjonalnie. Dopasowanie ignoruje polskie znaki i wielkość liter, a rozstrzelone tytuły („P E Ł N O”) są sklejane.
   - `exclude_hints`: słowa wykluczające; gdy któreś stoi na początku dokumentu, to nie ta klasa (np. „orzeka:” w wyroku KIO).
   - `hint_veto`: `always` (domyślnie, brak hintu unieważnia wybór modelu), `other_class` (tylko gdy pasują hinty innej klasy) albo `never`.
   - `rules`: reguły w języku naturalnym.
   - `examples`: few-shot, opcjonalnie.
   - `requires`: opcjonalna kontrola spójności w trybie hybrid (`when: Sekcja.pole`, `then: [Sekcja.inne_pole]`); gdy `when` ma wartość, a pole z `then` jest puste, ekstrakcja jest raz ponawiana.
3. Opisz pola w `fields`:
   - Typy: `text`, `number`, `integer`, `flag` (1/0), `enum` (z `options`), `object`, `array`.
   - Pole może mieć `validator` (`nip`, `krs`, `regon`, `bzp`, `ted`, `iban`, `date`, `amount`, `email`, `pesel`), `description` dla modelu i `nullable`.
   - Dla `array` podaj `key` (pola identyfikujące element, używane przez `eval`).
   - Pole wyliczane ze słownika: `derive: {from: pole, map: {...}}`.
4. Sprawdź: `python -m src classes`. Od tej chwili klasyfikator widzi nową klasę, a `run` zapisuje jej JSON.

Nowy walidator formatu to jeden wpis w `src/validators.py` (`REGISTRY`).

## Dla deweloperów

Środowisko przez [uv](https://docs.astral.sh/uv/): `uv sync --extra api`. Skróty: `make help`.

| Cel | Komenda |
|---|---|
| Przetwarzanie, diagnostyka, UI | `make run`, `make check`, `make gui` |
| UI w Dockerze / CLI w Dockerze | `make up`, `make docker-run` |
| Testy, lint, format | `make test`, `make test-web`, `make lint`, `make format` |
| Ewaluacja F1 | `make eval` (`MODE`, `MODEL`, `LIMIT`, `EXAMPLES`, `CACHE`) |
| Seria wariantów | `make sweep CONFIG=sweeps/przyklad.yaml` |
| `requirements.txt` (wymóg dostawy) | `make requirements` |

### Opcje `run`

| Opcja | Znaczenie |
|---|---|
| `--input`, `--output`, `--trace` | katalogi (domyślnie `input`, `output`, `trace`) |
| `--classes` | katalog z klasami YAML (domyślnie `CLASSES_DIR`) |
| `--mode hybrid\|llm_only` | tryb ekstrakcji (nadpisuje `EXTRACTION_MODE`) |
| `--workers N` | równoległość (domyślnie 4; pomiary czasu: 8) |
| `--doc-timeout S` | limit czasu na dokument (nadpisuje `DOC_TIMEOUT_S`; 0 = bez limitu) |
| `--cache DIR` | cache odpowiedzi LLM na dysku (domyślnie wyłączony) |

Kod wyjścia to 1, gdy któryś dokument zakończył się błędem (np. model niedostępny). Dokument spoza klas nie jest błędem.

### Zmienne środowiskowe

Wzór z wartościami: `.env.example`. Ten sam plik czytają skrypty `start.*`, `python -m src` i `docker compose`.

| Zmienna | Domyślnie | Znaczenie |
|---|---|---|
| `OPENAI_API_KEY`, `OPENAI_BASE_URL` | | klucz i adres API zgodnego z OpenAI |
| `LLM_MODEL` | | model ekstrakcji (i domyślny dla wszystkich zadań) |
| `CLASSIFY_MODEL`, `EXTRACT_MODEL` | `LLM_MODEL` | osobny model do klasyfikacji / ekstrakcji |
| `OCR_BACKEND` | `vlm` | `vlm` albo `tesseract` |
| `VLM_MODEL` | | model z wizją do skanów |
| `VLM_BASE_URL`, `VLM_API_KEY` | `OPENAI_*` | inny endpoint dla VLM |
| `EXTRACTION_MODE` | `hybrid` | `hybrid` albo `llm_only` |
| `DOC_TIMEOUT_S` | `240` | limit czasu na dokument w sekundach |
| `CITATION_THRESHOLD` | `85` | próg dopasowania cytatu (0–100) |
| `CLASSES_DIR` | `classes` | katalog klas |
| `LLM_CONFIG` | `config/llm.json` | parametry wywołań (`max_tokens`, `temperature`, `extra_body`) |
| `S3_BUCKET`, `S3_ENDPOINT_URL`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_CREATE_BUCKET` | | object storage dla UI; bez `S3_BUCKET` katalog `storage/` |
| `MAX_UPLOAD_MB` | `25` | limit rozmiaru pliku w UI |
| `WEB_PORT` | `8080` | port UI w `docker compose up` |

W kontenerze `localhost` to kontener, nie Twój komputer: dla LiteLLM na hoście ustaw `OPENAI_BASE_URL=http://host.docker.internal:4000/v1`.

### OCR skanów

PDF bez warstwy tekstowej jest czytany przez model z wizją: każda strona idzie jako obraz, a model zwraca przepisany tekst. Gdy VLM zawiedzie, a Tesseract jest zainstalowany, program użyje go zapasowo.

Tesseract jest opcjonalny i nie wchodzi do `requirements.txt` ani do obrazu Docker. Instalacja: program z językiem polskim (macOS `brew install tesseract tesseract-lang`, Debian/Ubuntu `sudo apt install tesseract-ocr tesseract-ocr-pol`, Windows: instalator z <https://github.com/UB-Mannheim/tesseract/wiki>), potem `pip install pytesseract` i `OCR_BACKEND=tesseract`.

### Ewaluacja

F1 per pole na przykładach z referencją (`data/dane/przyklad_NN/`):

```bash
uv run python -m src eval --mode hybrid
uv run python -m src eval --limit 10                 # szybki test
uv run python -m src eval --examples 01,02,13        # wybrane przykłady
uv run python -m src eval --dump results/dump        # predykcja, referencja i różnice per dokument
uv run python -m src sweep sweeps/przyklad.yaml      # porównanie modeli i ustawień
```

Raport pokazuje precision, recall i F1 per pole i łącznie, exact match dokumentu, poprawność klasyfikacji, odsetek zweryfikowanych cytatów, negatywy (ile PDF-ów spoza klas dostało `{}`) i czas z prognozą dla 150 PDF. Skaner organizatora nie jest opublikowany; nasze założenia porównania opisuje dokument projektowy (sekcja 7). Sweep zapisuje każdy wariant do `<out_dir>/<name>/`, a zestawienie do `summary.md`; wariant z błędem nie przerywa serii.

UI czyta dane do ewaluacji wg `config/eval-datasets.yaml` (najpierw object storage, potem katalog lokalny) i pokazuje raporty z `results/`. Wgranie zbiorów do bucketa: `uv run --extra api python -m scripts.upload_datasets`.

### Wdrożenie (Coolify)

Resource → Docker Compose → to repo, plik `docker-compose.yml`. Zmienne ustawia się w UI Coolify, domenę przypisuje się usłudze `web` (port 80). Proxy i TLS zapewnia Coolify, a `docker-compose.override.yml` (port 8080) działa tylko lokalnie.

## Struktura

```
src/               silnik (generyczny, nie zna nazw klas) i CLI: python -m src
src/api/           API (FastAPI): dokumenty, schematy, ewaluacja, storage
web/               UI (statyczny HTML + JS; w Dockerze nginx)
classes/           klasy dokumentów (YAML)
classes_examples/  przykład klasy do skopiowania (faktura)
config/            parametry LLM, rozmiary modeli, zbiory ewaluacji
sweeps/            konfiguracje serii ewaluacji
data/              przykłady organizatora, szablon input/output, dokument demo
results/           zapisane raporty ewaluacji (czytane przez UI)
docs/              dokument projektowy, schematy UZP, benchmark, API
input/, output/    wejście i wyjście run (puste w repo)
start.bat, start.sh, gui.bat   uruchomienie bez Dockera
```

## Co powstało podczas HackNation

Całe repozytorium powstało w trakcie HackNation (pierwszy commit 21.11.2026, 10:46): silnik ekstrakcji, klasy YAML, walidatory, OCR przez VLM, ewaluacja i sweep, API, UI oraz Docker. Dane wejściowe pochodzą od organizatora.

## Licencje

- Zależności: pypdf (BSD), pydantic (MIT), PyYAML (MIT), openai SDK (Apache-2.0), RapidFuzz (MIT), pypdfium2 (Apache-2.0/BSD), Pillow (HPND), python-dotenv (BSD), FastAPI (MIT), uvicorn (BSD), python-multipart (Apache-2.0), boto3 (Apache-2.0).
- Opcjonalnie: pytesseract (Apache-2.0), Tesseract (Apache-2.0).
- Front i Docker: nginx (BSD-2-Clause), fonty Source Sans 3 i Source Serif 4 (SIL OFL 1.1, `web/css/fonts/LICENSE.txt`).
- Modele: licencje według kart modeli Mistral AI (`docs/benchmark.md`).
