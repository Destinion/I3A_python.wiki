# Python - Syntaxe

Python je velmi jednoduchý case-sensitive jazyk na naučení, a to zejména díky své srozumitelné syntaxi, která je často přirovnávána k anglickému jazyku. Python kód se zapisuje do souborů s příponou `.py` a lze jej spouštět v jakémkoliv textovém editoru, který podporuje Python, nebo přímo z příkazové řádky.

## Jak stáhnout Python

Abyste mohli psát a spouštět Python kód, potřebujete nainstalovat Python interpret. Ten se stará o to, aby váš kód mohl být vykonán počítačem.

1. Otevřete oficiální webové stránky Pythonu: [python.org](https://www.python.org/).
2. Klikněte na tlačítko "Download" a vyberte správnou verzi Pythonu pro váš operační systém (Windows, MacOS, Linux).
3. Po stažení instalátoru Python spusťte instalaci a ujistěte se, že máte zaškrtnutou možnost **Add Python to PATH** (přidání Pythonu do systémové cesty) pro snadnější spouštění Pythonu z příkazové řádky.

## Proč potřebujete Python interpret?

Python interpret je program, který spouští váš Python kód. Protože Python není kompilovaný jazyk (například jako C nebo Java), váš kód se nepřekládá do spustitelného souboru, ale je interpretován za běhu. To znamená, že interpret překládá a vykonává Python kód řádek po řádku.

### Hlavní výhody používání Python interpretu:

- **Interaktivita**: Python interpret umožňuje okamžité spouštění příkazů. Můžete použít například interaktivní režim Pythonu (REPL), kde zadáte příkaz a okamžitě vidíte výstup.
- **Flexibilita**: Díky tomu, že je Python interpretován, můžete kód snadno měnit a ihned testovat změny.
- **Snadné ladění**: Když dojde k chybě, interpret zobrazí chybovou zprávu s informací, kde v kódu se chyba nachází.

## Jak otevřít Python soubor

1. **Textové editory**: Pro psaní a spouštění Python kódu můžete použít textové editory, jako jsou:
   - **VS Code**: Populární editor kódu s podporou rozšíření pro Python.
   - **PyCharm**: Profesionální vývojové prostředí pro Python.
   - **Sublime Text**: Lehčí editor s podporou více programovacích jazyků včetně Pythonu.
   
2. **Příkazová řádka**: Python kód můžete spustit přímo z příkazové řádky:
   - Na Windows otevřete `cmd`, navigujte do složky s vaším souborem `.py` a zadejte příkaz:
     ```bash
     python nazev_souboru.py
     ```
   - Na MacOS nebo Linux otevřete terminál a použijte podobný příkaz.

## Odsazování místo závorek

Na rozdíl od mnoha jiných jazyků, Python nepoužívá složené závorky `{}` k ohraničení bloků kódu (například v podmínkách nebo smyčkách). Místo toho Python používá odsazování (obvykle 4 mezery). Správné odsazení je klíčové pro strukturu programu.

Příklad:

```python
if podminka:
    print("Podmínka je pravdivá")
else:
    print("Podmínka je nepravdivá")


