# P2P file sharing

A Python networking coursework project exploring peer discovery and chunk-based PNG transfers. It is an educational prototype, not a secure internet-facing file-sharing service.

A three-person team wrote it. According to the project report (`2204document.docx`), the repository owner implemented the discovery process (`med_discovery.py`); his teammates wrote the announcer, uploader and downloader.

## Components

| File | Role |
| --- | --- |
| `med_announcer.py` | Splits the selected file into chunks and broadcasts availability. |
| `med_discovery.py` | Receives discovery messages and records available content. |
| `med_uploader.py` | Serves chunks from the configured local directory. |
| `med_downloader.py` | Requests chunks and reconstructs the selected content. |

The original `README.txt` uses older `chunk_*` filenames; the actual scripts in this repository use `med_*` names.

## Trying the coursework

Use a trusted, isolated local network and disposable sample PNG files. Review the hardcoded IP addresses, ports and filesystem paths in the scripts before running them. Update the uploader's `CHUNKS_DIRECTORY` and peer address for your own environment.

Start the uploader and discovery scripts in separate terminals, announce a sample PNG with `med_announcer.py`, then request its content name with `med_downloader.py`. The original coursework notes describe Hamachi-based testing; that historical statement is not a current integration-test result.

The scripts use Python's standard library. They are not packaged as a command-line application.

## Scope and limitations

- The intended example workflow transfers PNG files in chunks.
- Configuration is edited in source rather than supplied through a portable configuration file.
- Do not assume authentication, encryption, malicious-peer protection or recovery guarantees.
- Existing logs and example content describe historical runs, not reproducible benchmark results.
- Current maintenance verified Python syntax only; a multi-peer transfer was not re-run.

This project is retained to demonstrate networking concepts and the structure of a small distributed application.
