Project Title: AirWatch: City AQI Monitor

Team No: KLH/DSA-1/S03 /T10

Team Member Names & ID Numbers:
  1. 2620030251 - MAKKENA  SRI SAI CHARAN
  2. 2620030282 - KANTAMNENI  AKSHITH
  3. 2620030286 - SHAAN  INAMPUDI

Supervisor's Name: Dr. Madhavi Karumudi

Abstract:
  Pollution control boards publish hourly Air Quality Index (AQI) readings from many monitoring stations, but long arrays of raw numbers are hard for citizens and officials to act on.
  AirWatch: City AQI Monitor is a Data Structures and Algorithms project that turns such readings into alerts and trends, using synthetic station data produced by a linear congruential generator so that Java, Python and C++ versions see identical inputs.
  The project is built in six milestones, each using a technique taught in the course: counting and hashing to find the most common AQI category in 
  O(n); recursion (flood fill) to measure the connected polluted zone on a city grid; 2-D prefix sums to give the total of any rectangular city block in O(1) after O(RC) preprocessing; a fixed sliding window to find the worst 3-hour period in 
  O(n); binary search with two lower bounds to count the hours inside an AQI band in 
  O(log n); and a monotonic stack to find how many hours remain until the AQI gets worse in O(n).
  Every milestone is checked against the given worked examples and edge cases, and brute-force and efficient versions are compared through operation counts on growing inputs to confirm the Big-O analysis.
