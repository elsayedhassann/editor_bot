# Editor Bot - Telegram image & document toolbox

A Telegram bot (Python, `python-telegram-bot`) that edits images and converts documents from a chat.

## Features
| Menu option | What it does | Library |
|---|---|---|
| Remove Background | Cuts the background out of a photo | `rembg` |
| Enhance (Simple) | Sharpness / contrast enhancement | `Pillow` |
| Image -> PDF | Combines several images into one PDF | `img2pdf` |
| PDF -> Word | Converts a PDF to `.docx` | `pdf2docx` |
| Word -> PDF | Converts a `.docx` to PDF | `docx2pdf` |
| PDF -> Images | Exports each PDF page as an image | `pdf2image` |

The bot UI is in Arabic/English and uses a reply keyboard to choose the mode, then waits for the file.

## Setup
```bash
git clone https://github.com/elsayedhassann/editor_bot
cd editor_bot
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```
1. Create a bot with [@BotFather](https://t.me/BotFather) and copy the token.
2. Create a `.env` file next to `editor_telegram.py` (it is git-ignored, never commit it):
   ```
   TELEGRAM_TOKEN=your_token_here
   ```
3. Run: `python editor_telegram.py`

`pdf2image` needs [Poppler](https://poppler.freedesktop.org/) installed, and `docx2pdf` needs Microsoft Word (Windows/macOS).

## Notes
- The token is read from the environment, not hard-coded.
- The "subscribe to the channel" gate is a simple in-memory check (users confirm with a button); it does not verify the subscription with the Telegram API and resets when the bot restarts.
