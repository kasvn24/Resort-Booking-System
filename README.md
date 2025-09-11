## Resort Booking System OOPs (C++)

An interactive, console-based resort booking application written in C++. It guides a guest through registration, room selection, optional enjoyment features, and breakfast orders, then calculates the total cost with GST. It also includes a shortest-path utility (Dijkstra’s algorithm) to estimate walking distances between resort spots.

### Features
- **Guest registration**: Collects name, age, gender, email, phone, and details for accompanying people.
- **Room booking**: Supports 4 types of rooms with sample occupancy and per-day costs.
- **GST calculation**: Applies slab-based GST on rooms and features.
- **Enjoyment features**: Swimming pool, spa, night club, kid’s club, etc., with per-person/sport pricing.
- **Shortest path**: Uses Dijkstra’s algorithm to compute shortest distance between resort spots.
- **Breakfast ordering**: A simple menu to add items and quantities to the bill.
- **Final summary**: Prints a consolidated receipt of selections and costs.

### Project Structure
```text
Resort-Booking-System-main/
├─ project.cpp        # Main C++ source (all logic lives here)
├─ Book A Resort.pdf  # Project document (if any)
└─ README.md          # This file
```

### How It Works
The application runs as a guided prompt flow:
1. Registration for the main guest and companions.
2. Room availability and booking across four categories:
   - Single bed non-AC
   - Single bed AC
   - Double bed non-AC
   - Double bed AC
3. GST applied to room subtotal based on slabs.
4. Optional enjoyment features selection with quantity where applicable.
5. Optional breakfast ordering from a fixed menu.
6. Dijkstra’s algorithm computes shortest path between selected resort spots.
7. A final consolidated cost summary and optional service ratings.

### Build and Run
Requirements:
- A C++17-capable compiler (e.g., `g++`, `clang++`).
- macOS/Linux/WSL recommended for the sample command below.

Compile and run:
```bash
g++ -std=c++17 project.cpp -o resort && ./resort
```

If you prefer `clang++`:
```bash
clang++ -std=c++17 project.cpp -o resort && ./resort
```

### Sample Interaction
```text
Let's start our day, press 1
1
Welcome to our resort, Sir/Mam.
Now, you are in the resort's booking section, ...
Your first name - John
Your last name - Doe
Your age - 28
Your gender - Male
Your email_id - john@example.com
Your phone number - 9876543210
number of people - 2
...
We have following type of rooms ...
1. Single bed non ac rooms (cost - Rs.800)
2. Single bed ac rooms (cost - Rs.1300)
3. Double bed non ac rooms (cost - Rs.1100)
4. Double bed ac rooms (cost - Rs.2000)
Number of Single bed non ac rooms - 1
Number of Single bed ac rooms - 0
Number of Double bed non ac rooms - 0
Number of Double bed ac rooms - 1
...
The shortest path between Swimming Pool and Live Music is 500 meters.
...
Total cost :- Rs.XXXXX
```

### Algorithms and Data Structures
- **Dijkstra’s Algorithm**: Computes shortest distance between two indexed spots in the resort graph.
- **STL containers**: Uses `unordered_map`, `vector`, `set`, `list`, and pairs.

### Notes and Limitations
- This is a single-file, console-based demo; data is in-memory and resets each run.
- Some room occupancy and spot graph data are hard-coded for demonstration.
- Input validation is basic; unexpected inputs may cause issues.
- Dates shown for occupied rooms are placeholders (numeric expressions in code) and not parsed.

### Possible Improvements
- Persist bookings and menus with a database or JSON files.
- Replace hard-coded availability with real date handling.
- Separate concerns into modules/classes (I/O, pricing, features, graph, etc.).
- Add unit tests and CI.
- Support internationalization and currency formatting.
- Build a GUI or web frontend.

### Contributing
Contributions are welcome! Feel free to fork, create a feature branch, and open a pull request.

### License
Specify your license here (e.g., MIT). If unsure, consider adding an `LICENSE` file with the MIT license.

### Acknowledgements
- Built with C++17 STL.
- Example resort features and costs for demonstration purposes only.


