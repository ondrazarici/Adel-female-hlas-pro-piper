# Adél — instalace a první test

Tento návod popisuje, jak spustit zakoupený hlasový model Adél pomocí balíčku Piper TTS pro Python v Linuxu nebo Windows.

Balíček Adél obsahuje dva soubory, které patří k sobě:

- **Adel.onnx** — samotný hlasový model
- **Adel.onnx.json** — konfigurace hlasového modelu

Oba soubory ponechte ve stejné složce. Název konfiguračního souboru musí zůstat přesně **Adel.onnx.json**.

## 1. Rozbalení zakoupeného ZIP archivu

ZIP archiv stažený z Ko-fi rozbalte do složky, kterou snadno najdete. Například:

- Linux: `~/voices/adel/`
- Windows: `C:\voices\adel\`

U firemního balíčku si společně se soubory uschovejte také dodaný licenční dokument. Ten určuje, jak smíte používat vytvořené nahrávky a samotný model.

## 2. Instalace Piperu v Linuxu

Otevřete terminál a spusťte:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install piper-tts
```

Poté přejděte do složky, ve které máte oba soubory Adél, nebo v následujících příkazech použijte jejich úplné cesty.

## 3. Instalace Piperu ve Windows

Otevřete PowerShell v pracovní složce a spusťte:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install piper-tts
```

Piper můžete spouštět přímo přes Python z virtuálního prostředí. Není nutné prostředí samostatně aktivovat.

## 4. Vytvoření testovací WAV nahrávky

Příkazy spusťte ze složky, ve které se nacházejí soubory modelu Adél.

### Linux

```bash
python -m piper \
  -m ./Adel.onnx \
  -c ./Adel.onnx.json \
  -f ./Adel-test.wav \
  -- "Dobrý den, tohle je test českého hlasu Adél."
```

### Windows PowerShell

```powershell
.\.venv\Scripts\python.exe -m piper -m .\Adel.onnx -c .\Adel.onnx.json -f .\Adel-test.wav -- "Dobrý den, tohle je test českého hlasu Adél."
```

V aktuální složce se vytvoří soubor **Adel-test.wav**. Otevřete jej ve svém přehrávači zvuku a poslechněte si výsledek.

## 5. Řešení běžných potíží

**Piper nemůže najít model**

Zkontrolujte, zda příkaz odkazuje na správné umístění souboru `Adel.onnx`. V případě potřeby použijte úplnou cestu k souboru.

**Piper nemůže najít nebo načíst konfiguraci**

Soubor `Adel.onnx.json` musí být ve stejné složce jako `Adel.onnx`. Zachovejte jeho přesný název a předejte jej pomocí parametru `-c`.

**Příkaz hlásí, že modul Piper není dostupný**

Ověřte, že používáte Python z toho virtuálního prostředí, do kterého jste Piper instalovali:

- Linux: aktivujte prostředí příkazem `source .venv/bin/activate`.
- Windows: použijte `.\.venv\Scripts\python.exe -m piper`.

**WAV soubor se přehraje, ale výslovnost nebo rytmus se liší od ukázky**

Výsledek může ovlivnit úprava textu, interpunkce, neobvyklá jména i nastavení syntézy. Pro první test použijte krátkou a jasně formulovanou českou větu.

## 6. Home Assistant a další integrace

Tento návod ověřuje model přímo pomocí Piperu. Home Assistant obvykle spouští Piper prostřednictvím kompatibilní služby nebo doplňku Wyoming/Piper.

Oba soubory modelu zkopírujte do adresáře s hlasy, který používá vaše instalace Piperu. Poté postupujte podle návodu konkrétního doplňku nebo služby. Přesná cesta i postup restartu se liší podle způsobu instalace.

## Kompatibilita a licence

Návod používá balíček `piper-tts` pro Python a lokální model ONNX. Pro tento test z příkazové řádky nepotřebujete cloudový TTS účet.

Licence určuje, jak smíte používat vytvořené nahrávky. Bez příslušného oprávnění nesmíte soubory modelu Adél dále prodávat, pronajímat, sdílet ani veřejně distribuovat. Podrobnosti najdete v licenčním dokumentu dodaném s nákupem.

## Oficiální dokumentace Piper TTS

- [Dokumentace příkazového řádku Piperu](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/CLI.md)
- [Dokumentace Python API Piperu](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/API_PYTHON.md)
