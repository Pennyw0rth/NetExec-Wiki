# Crawl MSSQL for Secrets

The `mssql_dumper` module searches user databases for sensitive columns (built-in PII/credential keywords) and optional regexes over cell values. Matches can be printed and saved for offline review.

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
| `USE_PRESET` | Use built-in PII/credential column keyword list | `True` |
| `SAVE` | Persist results | `True` |

#### References

{% embed url="https://x.com/al3x_n3ff/status/2036842304552497315" %}
