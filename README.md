# indictools-devanagari-rules

Just a quick reference repo for Hindi typing rules, Kruti Dev 010 Alt codes, and legacy-to-Unicode font mapping notes. I put this together while building the typing tools over at [IndicTools.in](https://indictools.in/).

If you work with legacy Indian fonts (like Kruti Dev or DevLys) or are preparing for typing exams like CPCT and SSC, you probably know how annoying character mapping can get. Here are the basic rules and codes I use most often.

## Why legacy Hindi fonts are tricky

Unlike modern Unicode fonts (like Mangal), older fonts like **Kruti Dev 010** are basically custom ASCII hacks. They map Hindi glyphs onto standard English keyboard keys. 

Because of this, converting text from Kruti Dev to Unicode isn't a simple find-and-replace job. A few things always break if you don't handle them properly:

- **Chhoti Ee ki Matra (`ि`):** When typing in Kruti Dev, you press the `f` key *before* the consonant. In Unicode, the matra always goes *after* the consonant.
- **Half-letters & Reph (`र्`):** Pressing `Z` puts the *Reph* on the previous letter in Kruti Dev, so any converter has to shift it backwards in Unicode.
- **Special characters:** Half of the conjunct letters don't even sit on normal keys—you have to memorize Windows Alt codes for them.

## Handy Kruti Dev 010 Alt Codes

Here is a cheat sheet of the most common `Alt + Numpad` codes you'll need when typing on Windows (make sure NumLock is on):

| Character | What it is | Kruti Dev Alt Code |
| :--- | :--- | :---: |
| **क्र** | Half Ka + Ra | `Alt + 0216` |
| **त्र** | Half Ta + Ra | `Alt + 0212` |
| **क्ष** | Half Ka + Sha | `Alt + 0228` |
| **ज्ञ** | Half Ja + Nya | `Alt + 0234` |
| **श्र** | Half Sha + Ra | `Alt + 0223` |
| **द्व** | Half Da + Va | `Alt + 0222` |
| **द्य** | Half Da + Ya | `Alt + 0219` |
| **हृ** | Ha + Ri matra | `Alt + 0226` |
| **।** | Hindi Full Stop (Purna Viram) | `Alt + 0164` |

*(Note: These work properly on Windows. On Linux or Mac, legacy Alt-code input behaves differently depending on your desktop environment).*

## Tools I Built Using These Rules

I've turned these mapping tables into a few free, lightweight web tools so you don't have to install heavy software just to fix a document or practice typing:

- **[Kruti Dev to Unicode Converter](https://indictools.in/kruti-dev-to-unicode/)** – Paste legacy Kruti Dev text and get clean Unicode output.
- **[Mangal to Kruti Dev Converter](https://indictools.in/mangal-to-kruti-dev/)** – Useful if you need to take Unicode text into older DTP apps like PageMaker or CorelDRAW.
- **[Hindi Typing Speed Test](https://indictools.in/hindi-typing-test/)** – Built specifically for CPCT exam practice (supports Remington Gail, CBI, and Inscript).
- **[Full Kruti Dev Alt Codes List](https://indictools.in/kruti-dev-alt-codes/)** – The complete table if you need a code that isn't listed above.
- **[Font Detector](https://indictools.in/font-detector/)** – Paste any garbled Hindi text to figure out which legacy font it was typed in.

---

Found a bug in any of the character mappings or want to add more Alt codes? Feel free to open an issue or send a PR. 

Check out the full set of tools at **[IndicTools.in](https://indictools.in/)**.
