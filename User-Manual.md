# Rock-Paper-Scissors Tournament Leaderboard - User Manual

## Table of Contents
1. [[Project Overview](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#project-overview)](#project-overview)
2. [[Prerequisites](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#prerequisites)](#prerequisites)
3. [[Installation & Setup](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#installation--setup)](#installation--setup)
4. [[Running the Application](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#running-the-application)](#running-the-application)
5. [[Using the Application](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#using-the-application)](#using-the-application)
6. [[Game Modes](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#game-modes)](#game-modes)
7. [[API Documentation](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#api-documentation)](#api-documentation)
8. [[Technical Implementation](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#technical-implementation)](#technical-implementation)
9. [[Data Persistence](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#data-persistence)](#data-persistence)
10. [[Troubleshooting](https://claude.ai/chat/0b4631a7-1a73-45dc-a486-e70a10c25219#troubleshooting)](#troubleshooting)

---

## Project Overview

This Flask-based web application implements a persistent, multi-player Rock-Paper-Scissors tournament system. The project demonstrates proficiency in Python's fundamental data structures (Dictionary, List) and algorithms (Sorting, Searching).

**Key Features:**
- Global leaderboard tracking for all players
- Two game modes: Player vs Player (PvP) and Player vs CPU
- Turn-based gameplay with privacy mechanics
- Persistent data storage with automatic backups
- RESTful API architecture
- Responsive, cross-browser compatible design

---

## Prerequisites

Before running this application, ensure you have the following installed:

- **Python 3.7 or higher**
- **pip** (Python package installer)
- A modern web browser (Chrome, Firefox, Safari, or Edge)

---

## Installation & Setup

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd <repository-name>
```

### Step 2: Install Dependencies

The project uses a `requirements.txt` file for dependency management. Install all required packages:

```bash
pip install -r requirements.txt
```

**Required Packages:**
- Flask (web framework)
- Additional dependencies as specified in requirements.txt

### Step 3: Verify Installation

Check that Flask is installed correctly:

```bash
python -c "import flask; print(flask.__version__)"
```

---

## Running the Application

### Start the Flask Server

From the project root directory, run:

```bash
python app.py
```

Or:

```bash
flask run
```

### Access the Application

Once the server starts, you'll see output similar to:

```
 * Running on http://127.0.0.1:5000
 * Running on http://<your-ip>:5000
```

Open your web browser and navigate to:

```
http://127.0.0.1:5000
```

or

```
http://localhost:5000
```

### Stopping the Server

Press `Ctrl+C` in the terminal to stop the Flask server.

---

## Using the Application

### First-Time Setup

1. **Access the home page** at `http://localhost:5000`
2. **Choose a game mode:**
   - **Player vs Player (PvP):** Two human players
   - **Player vs CPU:** Play against the computer

### Playing Your First Game

#### For PvP Mode:

1. Enter **Player 1 Name** in the first input field
2. Enter **Player 2 Name** in the second input field
3. Click the **"Start Game"** button
4. **Take turns making selections:**
   - Player 1 makes their choice (Rock, Paper, or Scissors)
   - Click "Lock Choice" to confirm
   - Player 2 then makes their choice
   - Click "Lock Choice" to confirm
5. View the round result
6. Repeat for all 10 rounds
7. After 10 rounds, the game ends and the winner is displayed

#### For Player vs CPU Mode:

1. Enter your **Player Name**
2. Click **"Start Game"**
3. Make your selection (Rock, Paper, or Scissors)
4. Click **"Lock Choice"**
5. The CPU automatically makes its choice
6. View the round result
7. Continue for all 10 rounds

### Subsequent Games (Winner Retention Feature)

After completing a 10-round game:

- The **winner** is automatically set as Player 1 for the next game
- Their name is **locked** and cannot be edited
- Enter a **new opponent name** for Player 2
- This ensures tracking of at least 5 unique players across the tournament

### Viewing the Leaderboard

The leaderboard is displayed on the right side of the game interface and updates automatically after each game.

**Two Sorted Views:**

1. **Alphabetical View:** Players sorted by name (A-Z)
2. **Score View:** Players sorted by cumulative score (highest to lowest)

**Displayed Statistics:**
- Player Name
- Total Score (cumulative points across all games)
- Games Won (total number of 10-round games won)

---

## Game Modes

### Player vs Player (PvP)

**Features:**
- Turn-based gameplay
- Privacy mechanics: Current player's choices are hidden from the opponent
- Turn indicator shows whose turn it is
- Both players must be present at the device

**How Privacy Works:**
- When Player 1 is selecting, Player 2's area is blurred
- After Player 1 locks their choice, Player 2's area becomes accessible
- This ensures fair play without revealing choices

### Player vs CPU

**Features:**
- Single-player experience
- Instant gameplay (no waiting for opponent)
- CPU makes random choices
- Same scoring rules as PvP

**CPU Behavior:**
- Makes random selections with equal probability
- Choices are revealed immediately after player locks their selection
- No artificial intelligence or pattern recognition

---

## API Documentation

The application exposes RESTful API endpoints for programmatic access:

### POST /api/player/register

**Description:** Creates a new player resource if they don't exist.

**Request Body:**
```json
{
  "name": "PlayerName"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Player registered successfully"
}
```

### POST /api/game/start

**Description:** Initializes a new 10-round game between two players.

**Request Body:**
```json
{
  "player1": "Player1Name",
  "player2": "Player2Name",
  "mode": "pvp"
}
```

**Response:**
```json
{
  "success": true,
  "game_id": "unique-game-id",
  "rounds_total": 10
}
```

### POST /api/game/play_round

**Description:** Executes one round of RPS, updates scores, and returns the result.

**Request Body:**
```json
{
  "player1_choice": "rock",
  "player2_choice": "paper"
}
```

**Response:**
```json
{
  "success": true,
  "winner": "Player2Name",
  "player1_score": 3,
  "player2_score": 4,
  "round_number": 4
}
```

### GET /api/leaderboard

**Description:** Retrieves the complete, current leaderboard.

**Response:**
```json
{
  "success": true,
  "leaderboard_by_name": [
    {"name": "Alice", "score": 45, "games_won": 3},
    {"name": "Bob", "score": 38, "games_won": 2}
  ],
  "leaderboard_by_score": [
    {"name": "Alice", "score": 45, "games_won": 3},
    {"name": "Bob", "score": 38, "games_won": 2}
  ]
}
```

---

## Technical Implementation

### Required Data Structures

#### 1. Central Data Store: Dictionary (LEADERBOARD)

**Purpose:** Single source of truth for all player data with O(1) lookup time.

**Structure:**
```python
LEADERBOARD = {
    "PlayerName": {
        "score": 45,
        "games_won": 3
    }
}
```

- **Key:** Unique player name (String)
- **Value:** Nested dictionary with player statistics
- **Time Complexity:** O(1) for search and update operations

#### 2. Leaderboard Presentation: Lists & Sorting

**Purpose:** Generate sorted views for display.

**Implementation:**
```python
# Convert dictionary to list
players_list = [
    {"name": name, **stats} 
    for name, stats in LEADERBOARD.items()
]

# Sort alphabetically
sorted_by_name = sorted(players_list, key=lambda x: x['name'])

# Sort by score (descending)
sorted_by_score = sorted(players_list, key=lambda x: x['score'], reverse=True)
```

**Algorithm:** Python's built-in `sorted()` function with lambda keys
**Time Complexity:** O(n log n) for sorting

### Game Logic

**Round Determination:**
```python
def determine_winner(choice1, choice2):
    if choice1 == choice2:
        return "tie"
    elif (choice1 == "rock" and choice2 == "scissors") or \
         (choice1 == "paper" and choice2 == "rock") or \
         (choice1 == "scissors" and choice2 == "paper"):
        return "player1"
    else:
        return "player2"
```

**Scoring:**
- Winner of each round: +1 point
- Tie: 0 points for both players
- Game consists of exactly 10 rounds
- Cumulative scores are tracked across all games

---

## Data Persistence

### Storage Mechanism

**File:** `leaderboard_data.json`

**Format:**
```json
{
  "PlayerName": {
    "score": 45,
    "games_won": 3
  }
}
```

### Data Integrity Features

1. **SHA-256 Checksums:** Each save includes a checksum to verify data integrity
2. **Automatic Backups:** Previous version is backed up before each save
3. **Atomic Writes:** Data is written to a temporary file first, then moved
4. **Error Recovery:** If corruption is detected, the backup is restored

### Files Generated

- `leaderboard_data.json` - Current leaderboard data
- `leaderboard_data.json.backup` - Previous version backup
- `leaderboard_data.json.checksum` - SHA-256 hash of current data

### Data Location

All data files are stored in the project root directory alongside `app.py`.

---

## Troubleshooting

### Common Issues

#### Issue: "Address already in use" error

**Solution:**
```bash
# Find and kill the process using port 5000
lsof -ti:5000 | xargs kill -9

# Or use a different port
flask run --port 5001
```

#### Issue: "Module not found" error

**Solution:**
```bash
# Ensure you're in the correct directory
cd <project-directory>

# Reinstall dependencies
pip install -r requirements.txt
```

#### Issue: Leaderboard not updating

**Solution:**
- Check browser console for errors (F12)
- Verify `leaderboard_data.json` file permissions
- Ensure the Flask server is running
- Hard refresh the page (Ctrl+F5)

#### Issue: CSS not displaying correctly in Safari

**Solution:**
- The application includes vendor prefixes for Safari compatibility
- Ensure Safari is updated to the latest version
- Clear browser cache

#### Issue: Turn indicator not showing

**Solution:**
- This was a previous bug that has been fixed
- Ensure you're using the latest version of the code
- Check that JavaScript is enabled in your browser

### Browser Compatibility

**Fully Tested:**
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

**Known Issues:**
- Older browsers may not support CSS backdrop-filter effects
- Internet Explorer is not supported

---

## Testing the Application

### Recommended Test Sequence

1. **Test PvP Mode:**
   - Create two players (e.g., "Alice" and "Bob")
   - Play a complete 10-round game
   - Verify winner is displayed correctly
   - Check that winner becomes Player 1 for next game

2. **Test Winner Retention:**
   - After first game, verify winner's name is locked as Player 1
   - Enter a new Player 2 name
   - Start and complete another game

3. **Test CPU Mode:**
   - Switch to CPU mode
   - Enter player name
   - Complete a 10-round game
   - Verify CPU makes random choices

4. **Test Leaderboard:**
   - Verify both sorted views display correctly
   - Check that scores accumulate across games
   - Confirm games_won counter increments

5. **Test Persistence:**
   - Close the browser
   - Stop the Flask server
   - Restart the server
   - Verify all player data persists

6. **Test 5 Unique Players:**
   - Play multiple games with at least 5 different player names
   - Verify all players appear in the leaderboard

---

## Additional Notes

### Academic Requirements Met

✅ **Dictionary Data Structure:** Global LEADERBOARD with O(1) access  
✅ **List Data Structure:** Conversion for leaderboard display  
✅ **Sorting Algorithm:** Two sorted views (by name and score)  
✅ **Searching:** Efficient player lookup in dictionary  
✅ **RESTful API:** All 4 required endpoints implemented  
✅ **10-Round Games:** Each game consists of exactly 10 rounds  
✅ **Winner Retention:** Winner becomes Player 1 for next game  
✅ **5 Unique Players:** System tracks unlimited unique players  
✅ **Leaderboard Display:** Two sorted sections as required  

### Performance Characteristics

- **Player Lookup:** O(1) average time complexity
- **Score Update:** O(1) average time complexity
- **Leaderboard Generation:** O(n log n) for sorting
- **Memory Usage:** O(n) where n is number of unique players

---

## Contact & Support

For issues or questions about this project:
- Check the troubleshooting section above
- Review the source code comments
- Test with the provided demo video
- Verify all dependencies are correctly installed

---

**Project:** CSCI 210 Final Project  
**Application:** Rock-Paper-Scissors Tournament Leaderboard  
**Framework:** Flask (Python)  
**Author:** Aric  
**Course:** CSCI 210 - Data Structures and Algorithms