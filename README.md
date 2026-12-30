# Python Network Analysis Tools

Three command-line tools I wrote for CSC 361 (Computer Communications and
Networks) at the University of Victoria, Fall 2026. They use only the Python
standard library, so there is nothing to install. Python 3.8 or newer is needed.

| Folder | What it does |
|---|---|
| `website_tester` | Connects to a website and reports HTTP/2 support, cookies and password protection. Follows redirects. |
| `tcp_analyzer` | Reads a packet capture and reports each TCP connection's state, duration, packets and bytes, plus round-trip times. |
| `ip_analyzer` | Reads a traceroute capture and reports the routers on the path, IP fragments and the average round-trip time to each. |

Each folder has a `sample_output.txt`.

## Run them
    cd website_tester
    python WebTester.py https://www.uvic.ca

    cd tcp_analyzer
    python tcp_analysis.py capture.cap

    cd ip_analyzer
    python a3_analyzer.py traceroute.pcap

On Mac or Linux, use `python3`. The capture files used in the course are not
included, so supply your own PCAP file.

## What I learned
- How HTTP, TLS, TCP and IP fit together in real traffic
- How to read binary file formats and packet headers byte by byte
- How to match requests with replies to measure round-trip time
