## Crypto Trading Bot

Automate routine crypto trading workflows with a reliable, easy‑to‑use Python bot. Crypto Trading Bot helps you save time by handling repetitive actions and executing predefined routines on your behalf.

---

### Highlights

- **Automated routines**: Executes supported tasks hands‑free based on your configuration.
- **Account handling**: Manages one or multiple accounts as configured.
- **Scheduling**: Runs on intervals without manual intervention.
- **Verbose logging**: Clear, timestamped console output for visibility.

---

### Quick start

1) Ensure prerequisites are installed
   - **Python 3.9+**
   - **pip** (Python package installer)

2) Install dependencies
```bash
pip install -r requirements.txt
```

3) Configure your settings in `query.txt`
```bash
# Example keys (adapt to your setup)
key_1=VALUE_1
key_2=VALUE_2
```
- Put each key/value on a new line as `key=value`.
- Keep this file private; do not commit secrets.

4) Run the bot
```bash
python bot.py
```

When running successfully, the bot will begin automating supported actions per your configuration.

---

### Installation (details)

1) Clone the repository
```bash
git clone https://github.com/harsimranjit-passion/crypto-trading-bot
cd crypto-trading-bot
```

2) (Optional) Create and activate a virtual environment
```bash
python -m venv .venv
.\.venv\Scripts\activate
```

3) Install Python dependencies
```bash
pip install -r requirements.txt
```

---

### Configuration

Place a `query.txt` file at the project root. Use the format shown above. Keep this file private and do not commit it to version control.

Tips:
- If you manage multiple accounts, prepare distinct `query.txt` files per account and run the bot separately for each configuration.
- Validate your configuration values before starting the bot.

---

### Troubleshooting

- **Python not found**: Install Python 3.9+ and ensure `python` and `pip` are on your PATH.
- **Dependency errors**: Re‑run `pip install -r requirements.txt` and check your internet connection.
- **Authentication/permission issues**: Re‑create `query.txt` carefully and confirm your configuration keys/values are correct.
- **Unexpected crashes**: Share the full error message when opening an issue so it’s easier to help.

---

### Contributing

Contributions are welcome!
- Open an issue to discuss improvements or report bugs.
- Fork the repo and submit a pull request with clear, minimal edits.
- If you find this useful, please ⭐ the repository.

---

### Security

Please review our security guidelines and disclosure policy in [`SECURITY.md`](SECURITY.md) before reporting vulnerabilities.

---

### License

Licensed under the [MIT License](LICENSE).
