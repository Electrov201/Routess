# Routess
Routing project with python

| Layer                       | Technology             | Purpose                         |
| --------------------------- | ---------------------- | ------------------------------- |
| **Network Scanning**        | **Nmap**               | Discover devices on the network |
| **Python SDK**              | **python-nmap**        | Control Nmap from Python        |
| **Core Language**           | **Python 3**           | Processing, logic, API          |
| **Topology Graph**          | **NetworkX**           | Build device graph              |
| **Visualization**           | **Graphviz**           | Generate network map images     |
| **Web Dashboard**           | **Flask**              | Display results in browser      |
| **Data Storage (optional)** | **SQLite**             | Save scan history               |
| **Frontend**                | HTML + CSS + Bootstrap | Simple UI                       |


network-visualizer/
│
├── app/
│   ├── __init__.py
│   ├── scanner/
│   │   ├── __init__.py
│   │   ├── scan.py            # runs Nmap scans
│   │   ├── parser.py          # parses Nmap XML/JSON
│   │
│   ├── topology/
│   │   ├── __init__.py
│   │   ├── build_graph.py     # creates NetworkX graph
│   │   ├── visualize.py       # generates topology image w/ Graphviz
│   │
│   ├── web/
│   │   ├── __init__.py
│   │   ├── routes.py          # Flask routes
│   │   ├── controller.py      # connects scanner + topology to UI
│   │
│   ├── database/
│   │   ├── __init__.py
│   │   ├── models.py          # optional: store scan results
│   │   ├── db.py              # SQLite connection
│
├── templates/
│   ├── index.html              # homepage
│   ├── result.html             # topology view
│
├── static/
│   ├── css/
│   │   ├── style.css           # custom styling
│   ├── img/
│   │   ├── topology.png        # generated image saved here
│
├── tests/
│   ├── test_scan.py
│   ├── test_topology.py
│
├── config/
│   ├── settings.py             # network range, paths, configs
│
├── run.py                      # main Flask entry point
├── README.md                   # project overview
├── requirements.txt            # pip dependencies
└── .gitignore
