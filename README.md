# P2P file sharing

A Python networking coursework project exploring peer discovery and chunk-based PNG transfers. A peer splits a file into chunks and announces them over UDP broadcast; a downloader fetches the chunks over TCP and rebuilds the file. It is an educational prototype, not a secure internet-facing file-sharing service.

A three-person team wrote it. According to the project report (`2204document.docx`), the repository owner implemented the discovery process (`med_discovery.py`); his teammates wrote the announcer, uploader and downloader.

## How it works

| File | Role |
| --- | --- |
| `med_announcer.py` | Splits the selected file into five chunks and broadcasts their names on UDP port 5001 every 60 seconds. |
| `med_discovery.py` | Listens for announcements and records which IP address offers each chunk in `content_dictionary.txt`. |
| `med_uploader.py` | Serves requested chunks from the configured directory on TCP port 5000 and logs each upload to `upload_log.txt`. |
| `med_downloader.py` | Reads `content_dictionary.txt`, requests the chunks one by one and writes `<name>_result.png`, logging downloads to `Download_Log.txt`. |

The original `README.txt` uses older `chunk_*` filenames; the actual scripts in this repository use `med_*` names.

## Trying the coursework

You need Python 3; the scripts use only the standard library. Use a trusted, isolated local network and disposable sample PNG files.

Before starting, edit `med_uploader.py`:

- `SERVER_IP`: the address of the sharing machine on that network (the address discovery reports for it).
- `CHUNKS_DIRECTORY`: the folder you run the announcer from, because the chunks are written there.

Run each script in its own terminal. Discovery and the downloader must run from the same folder.

1. Downloading machine: `python med_discovery.py`
2. Sharing machine: `python med_uploader.py`
3. Sharing machine: `python med_announcer.py`, then enter the name of a PNG in the current folder, for example `bau.png`
4. Downloading machine, after discovery has printed the chunk names: `python med_downloader.py`, then enter the name without the extension, for example `bau`

The original coursework notes describe Hamachi-based testing; that historical statement is not a current integration-test result.

## Scope and limitations

- Transfers are not verified. Each chunk is read with a single socket read and has no length or checksum, so the rebuilt file can be incomplete without an error.
- Error handling is minimal. An unreachable peer or a missing chunk can stop the downloader or damage the result.
- There is no authentication or encryption. Run it only on a trusted, isolated local network.
- Downloaded chunks are not shared onward, and settings are edited in the source files.

There are no automated tests, and a multi-peer transfer has not been re-run during later maintenance. The committed logs and example files come from historical runs.

This project is retained to demonstrate networking concepts and the structure of a small distributed application.
