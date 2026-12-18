# Crawl MSSQL for Secrets

The `mssql_dumper` module searches user databases for sensitive **column names** (built-in PII/credential keywords via `USE_PRESET`) and optional **regexes over cell values** (`REGEX`). Matches can be printed and saved as JSON under `~/.nxc/modules/mssql-dumper/`.

***

#### Usage

```bash
nxc mssql <ip> -u user -p 'PASSWORD' -M mssql_dumper
```

### Custom column keywords and regex

```bash
nxc mssql <ip> -u user -p 'PASSWORD' -M mssql_dumper \
  -o LIKE_SEARCH=secret,email,iban \
  -o REGEX='(?i)bearer;\d{4}-\d{4}-\d{4}-\d{4}' \
  -o SAVE=True
```

### Module options

| Option | Description | Default |
| --- | --- | --- |
| `SHOW_DATA` | Print matched row/cell values | `True` |
| `LIKE_SEARCH` | Comma-separated column-name keywords, or path to a keyword file | (empty) |
| `REGEX` | Semicolon-separated regexes matched against cell values | (empty) |
| `USE_PRESET` | Use built-in PII/credential **column-name** keyword list | `True` |
| `SAVE` | Write matches to a JSON file under `~/.nxc/modules/mssql-dumper/` | `True` |

{% hint style="info" %}
System databases (`master`, `model`, `msdb`, `tempdb`) are skipped.
{% endhint %}

#### References
