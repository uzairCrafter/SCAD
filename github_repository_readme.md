# Software Construction and Development — Assignment 03

**Student Name:** Uzair Shah  
**Registration No:** SP24-BSE-028  
**Program:** BS Software Engineering — VI  
**Institution:** COMSATS University Islamabad, Attock Campus  
**CLO-2:** Apply AI-driven techniques for software design, development, and testing, including code generation, refactoring, and debugging.

---

## Repository Structure

```text
SCAD/
├── q3/
│   ├── app.py            # FastAPI spike comparing sync (/v1/bookings) vs queued (/v2/bookings)
│   └── locustfile.py     # Locust load test for 100 and 200 concurrent users
├── q4/
│   ├── app.py            # FastAPI spike (<60 lines) comparing polling (/status) vs SSE (/stream)
│   └── locustfile.py     # Locust load test for 50, 100, and 200 concurrent users
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation and setup guide
```

---

## Prerequisites & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/uzairCrafter/SCAD.git
   cd SCAD
   ```

2. **Create and activate a virtual environment (Recommended):**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install fastapi uvicorn locust pydantic
   ```

---

## Question 3: LibSeat — Sync vs. Queued Booking Spike

Evaluates whether synchronous booking confirmation (`300 ms` delay) meets the `p95 <= 1 s` target at 8:00 am opening rush compared to an asynchronous queue-and-worker approach.

### 1. Start the FastAPI Server
```bash
uvicorn q3.app:app --host 127.0.0.1 --port 8000
```

### 2. Run Locust Load Tests
In a new terminal, start Locust:
```bash
locust -f q3/locustfile.py --host http://127.0.0.1:8000
```
Open `http://localhost:8089` in your browser and run the following configurations (changing one variable per run):
* **Run 1 (`V1SyncBookingUser`):** Users = `100`, Spawn rate = `20`
* **Run 2 (`V1SyncBookingUser`):** Users = `200`, Spawn rate = `20`
* **Run 3 (`V2QueuedBookingUser`):** Users = `100`, Spawn rate = `20`
* **Run 4 (`V2QueuedBookingUser`):** Users = `200`, Spawn rate = `20`

---

## Question 4: CampusEats — Polling vs. Server-Sent Events (SSE)

Evaluates whether periodic HTTP polling (`/status/{order_id}`) or persistent Server-Sent Events (`/stream/{order_id}`) best meets the `<= 3 s` order status update requirement across 50 simulated orders.

### 1. Start the FastAPI Server
```bash
uvicorn q4.app:app --host 127.0.0.1 --port 8000
```

### 2. Run Locust Load Tests
In a new terminal, start Locust:
```bash
locust -f q4/locustfile.py --host http://127.0.0.1:8000
```
Open `http://localhost:8089` in your browser and test each user class (`PollingUser` and `SSEUser`) separately at:
* **50 Users** (Spawn rate: `20`)
* **100 Users** (Spawn rate: `20`)
* **200 Users** (Spawn rate: `20`)

---

## Summary of Findings
* **Q3 (LibSeat):** `/v1/bookings` fails the `p95 <= 1 s` target under burst load (`2,100 ms` at 100 users, `5,400 ms` at 200 users), whereas `/v2/bookings` easily passes (`25 ms` at 100 users, `45 ms` at 200 users).
* **Q4 (CampusEats):** SSE (`/stream/{order_id}`) delivers order transitions within `55–90 ms` with significantly lower request overhead than 2-second polling (`~2,015–2,120 ms` worst-case staleness).