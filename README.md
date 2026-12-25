# Intonation Made Simple

An interactive web page that lets you hear how the rise and fall of the voice (intonation, التنغيم) changes meaning. The words stay the same; only the pitch of the voice changes. The page is in Arabic, with English terms beside the main concepts.

**[Open the page](https://ibrahimsobh.github.io/intonation/)**

[![The "Try it yourself" section: the sentence and tone choices on the right, and the pitch line of the Arabic sentence "You are ready" with its falling tone on the left](try-it-yourself.png)](https://ibrahimsobh.github.io/intonation/)

*The "Try it yourself" section, with the falling tone of «أنت جاهز» ("You are ready").*

## What you can do

- Hear one sentence as a statement, a question or an unfinished thought, and watch its pitch line move with the sound
- Hear «أحسنت» ("Well done") with a gentle fall and with a sharp rise
- Hear one Arabic sentence as plain speech, then with the voice moving in each of eight maqamat
- See what sets each of the eight maqamat apart, drawn as a ladder with uneven steps, with the feeling people often link to it
- Compare Arabic with English: "You are ready." and "You are ready?"
- See which Arabic letters are voiced and which are voiceless, and why the pitch line breaks
- Read short notes on reading aloud, public speaking and Quran recitation, with sources
- See briefly why intonation matters for text-to-speech and AI

The page is about speech, not music. It has no instruments, and it contains no recording of Quran recitation.

## Terms

| Arabic | English |
|---|---|
| التنغيم | Intonation |
| طبقة الصوت | Pitch |
| نبر الكلمة (one syllable inside a word is stronger) | Word stress |
| خط الصوت | Pitch contour |
| النغمة الهابطة / الصاعدة / المستوية | Falling / rising / level tone |
| الوقف | Pause |
| المقطع | Syllable |
| الحروف المهموسة / المجهورة | Voiceless / voiced consonants |
| المقام | Maqam (melodic mode) |

## How it works

The page contains one short recording of each sentence. When you press a button, code in the browser changes the pitch of that recording (a method called PSOLA) and draws the line that shaped the sound. In the short sentences, the words and the timing stay the same. In the eight maqamat, some vowels are also lengthened, equally in all eight.

The whole page is one HTML file, `index.html`. It uses no libraries, loads nothing from the internet, and works offline once downloaded. The layout fits computers and phones.

## Limits

- The voices are computer voices, not recordings of people talking.
- The patterns are common tendencies, not rules. They vary by dialect and situation.
- Everyday speech does not follow a maqam. The feeling linked to each maqam is a common impression.

## Voices and fonts

| Item | Source | Licence |
|---|---|---|
| Arabic voice "Kareem" | [Piper](https://huggingface.co/rhasspy/piper-voices/tree/main/ar/ar_JO/kareem) | No clear licence found |
| English voice | Piper, made from the [LJ Speech](https://keithito.com/LJ-Speech-Dataset/) recordings | Public domain |
| Amiri and IBM Plex Sans Arabic | Fonts stored in the page | SIL Open Font License 1.1 |

The pitch of every voice was changed by code. The timing of the Arabic voice was also changed in the maqamat section.

## Licence

The code and the text of this page are under the [MIT License](LICENSE). The licence does not cover the voice recordings and the fonts, which keep the terms in the table above.

## Sources

The page lists its sources at the end, with links.

## Related projects

- [Voice Editor](https://github.com/IbrahimSobh/voiceeditor): edit speech with classic signal processing, with interactive lessons
- [Maqamat Made Simple](https://github.com/IbrahimSobh/maqamat): an interactive Arabic page about the maqamat
