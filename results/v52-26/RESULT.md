# Cloud Result: v52-26

- status: **failed**
- finished: 2026-12-30T03:31:23+00:00
- duration: 0.08s
- files: 1

## Files
- `job.py` (11082 bytes)

## Log tail

```

[stderr]
Traceback (most recent call last):
  File "/home/runner/work/cloud-open-12/cloud-open-12/results/v52-26/job.py", line 199, in <module>
    SPEC = {"domain": "web_archive_search", "category": "text", "base": "https://archive.org/advancedsearch.php?q={q}&fl[]=identifier,title,description,mediatype&rows=100&page={p}&output=json", "kind": "json_path", "path": "response.docs", "regex": {"id": "identifier", "title": "title", "summary": "description", "url": "identifier"}, "fields": {}, "queries": ["subject%3A%22artificial+intelligence%22", "mediatype%3Atexts+AND+AI", "collection%3Anasa"], "pages": 3, "cloud": true, "bot": false, "prefix": "", "opts": {}, "note": ""}
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?

```